# Building and packaging

How ncmake turns a checkout into a runtime build and a release tarball — one staged file set that is byte-for-byte what a release ships.

## 🔨 Building

```sh
make build
```

runs the detected build commands, each in its container:

- `composer install --no-dev --prefer-dist --no-progress` when `composer.json` declares runtime requirements; the app's own `post-install-cmd` runs with it, which is where an app moves dependencies into a prefixed namespace under `lib/Vendor`
- `composer run-script --no-dev <script>` after it, when that step is a script of its own that no install event runs: one that regenerates the autoloader (`dump-autoload`) and writes a git-ignored path below a shipped directory, such as `lib/Vendor`, that the install left missing. Where several scripts qualify, the build stops and names them; `php_build_cmd` in `ncmake.mk` then states which one the release runs
- `npm ci && npm run build` when `package.json` has a `build` script, with the package manager the lock file belongs to

The lock file decides how the frontend is installed. `package-lock.json` or `npm-shrinkwrap.json` means `npm ci`, `pnpm-lock.yaml` means `pnpm install --frozen-lockfile`, and `yarn.lock` means `yarn install --immutable` (Yarn 1: `--frozen-lockfile`), followed by `run build` of the same package manager. pnpm and yarn come through corepack, in the version the `packageManager` field of `package.json` names; on Node 25 and later, which no longer ship corepack, it is installed into the container first. An app without any lock file still builds, with `npm install`, and the build says that the result is not reproducible, since every build resolves the dependencies anew.

The frontend can also live in `js/`: with `js/package.json` and no `package.json` at the root, `make build` and `make npm` run in `js/`, with the lock file, `engines` and `packageManager` found there, and the analysers read the frontend there too. `js/node_modules/` never ships. The build output is what an ignore rule under `js/` names besides `node_modules`, in the root `.gitignore` or in `js/.gitignore`, and `make dist` refuses while it is missing. `make version` bumps the `package.json` at the root only.

When a step fails, its last line quotes the first line of its output that has the form of an error, as `composer stopped at: …` or `npm stopped at: …` (`pnpm`, `yarn`). A step that failed on a lost connection while it fetched runs again (see [[Getting started]]); the quoted line then comes from its last try. Composer and npm close with the path of a debug log, the usage of a command or a stack trace; the cause stands above that.

When a side does not apply, it is skipped with a note. Apps with special build steps override the commands in `ncmake.mk` (see [[Per-app tuning]]).

For everything beyond the release build there are generic pass-through targets running in the same throwaway containers — the host needs no toolchain even for the dev setup:

```sh
make composer ARGS=install       # install dependencies INCLUDING dev tools (vendor-bin etc.)
make composer ARGS="test:unit"   # run a composer script
make psalm                       # run static analysis (psalm) on the newest PHP Nextcloud runs on
make cs                          # check the coding style (PHP CS Fixer) on the PHP floor
make npm ARGS=ci                 # install frontend dependencies
make npm ARGS="run test"         # run the frontend tests
```

`make psalm` runs `composer psalm` on ncmake-php at the PHP ceiling of Nextcloud master, because psalm needs a newer runtime than the build floor; run `make composer ARGS=install` once beforehand to install the dev tools. Pass extra flags straight to psalm with `make psalm ARGS="..."`; they are forwarded past composer's own options (`composer psalm -- ...`), so e.g. `make psalm ARGS="--show-info=true"` reaches psalm rather than being eaten by composer. `make composer` uses that same current image by default; only `make build`, for package-correct resolution, and `make cs` drop to the min-version. Add `PHP=min` to route any other composer command through the build floor instead.

`make cs` runs `composer cs:check` on the build floor, as the `lint-php-cs` workflow of Nextcloud does: PHP CS Fixer refuses a PHP newer than the syntax it knows, and the ceiling of Nextcloud master can be one. `make cs FIX=1` runs `composer cs:fix`, which rewrites the files. It needs the same dev tools as `make psalm`, and `ARGS` is forwarded the same way.

`make dist-clean` resets to a pristine checkout first (it removes every git-ignored build output: `vendor/`, `node_modules/`, `js/`, caches), so

```sh
make dist-clean && make build
```

is the reproducible from-scratch build.

> [!TIP]
> Once `js/` is built, `make bundle-report` says what a browser actually downloads when a page of the app opens, and which packages those bytes come from. → **[[Bundle analysis]]**

## 📦 Packaging: the shipped file set

What ends up in a release is defined as an **allowlist** (the keep model), not as an exclude list. Shipped are the standard app paths, each only when it exists:

```text
appinfo/ lib/ l10n/ templates/ img/ css/ js/ vendor/ composer/ LICENSES/
CHANGELOG.md CHANGELOG.*.md AUTHORS AUTHORS.md REUSE.toml COPYING COPYING.md LICENSE LICENSE.md
```

A kept file takes its REUSE sidecar along: with `CHANGELOG.md.license` next to `CHANGELOG.md`, both are shipped, so the tarball states the license of every file it carries. `CHANGELOG.<code>.md` is a translated changelog, which the App Store reads next to `CHANGELOG.md`; `make changelog-lint` names one whose code the store does not know (see [[Checkout audit]]). `composer/` is the app's autoloader, which the server loads instead of its own fallback for `lib/`; since it requires `vendor/autoload.php`, an app that has `composer/autoload.php` and a `composer.json` gets the composer step even when it requires nothing but `php`. So does an app with a shipped PHP file that requires `vendor/autoload.php` by a fixed path, since the server stops at that require while `vendor/` is missing; `make build` names the file. Without a `composer.json` there is nothing to install, and a committed `vendor/` is shipped as it is. A file of the list that your release should not carry is dropped through `.nextcloudignore`, and a file the list does not name, such as `README.md`, is added through `keep_extra` in `ncmake.mk`. A directory that ends up empty is not staged, as in the App Store tarballs krankerl builds: the submodule placeholder a vendor package brings from its dist archive, or a directory whose only files `.nextcloudignore` removes.

> [!NOTE]
> A new dev file in your repository can never leak into the tarball, because it is not on the list. The other side of that: a directory the code reads at run time and the list does not name is left out just as silently, and the build passes. `make consistency-audit` names such a directory, with the `keep_extra` line that ships it (see [[Checkout audit]]).

```mermaid
flowchart LR
    A[working tree] -- "allowlist<br>+ .nextcloudignore" --> B["build/stage/&lt;app_id&gt;/"]
    B -- "tar (make dist)" --> C["build/artifacts/dist/<br>&lt;app_id&gt;-&lt;version&gt;.tar.gz"]
    B -- "rsync (make rsync)" --> D["&lt;apps-dir&gt;/&lt;app_id&gt;/"]
    B -- "docker cp (make cp)" --> E["&lt;container&gt;:&lt;apps-dir&gt;/&lt;app_id&gt;/"]
```

`make dist` materializes the file set once into a staging directory and packs it; `make rsync` and `make cp` deploy the very same staging directory. One mechanism, one source of truth: what you deploy for testing is byte-for-byte what a release ships. With the audit module, `make dist` checks the staged tree for keys and tokens before it packs it and stops on one; `NO_SECRETS_AUDIT=1` packs regardless ([[Checkout audit]]).

That staging directory is also what gets hashed when an app carries a server-side integrity signature: `appinfo/signature.json` is written into the staged tree, never into the checkout, so the hashed file set is the shipped file set. See [[Integrity signature]].

## 🚀 Deploying to a test instance

```sh
make build
make rsync TARGET=/var/www/nextcloud/apps OCC=1
```

`make rsync` deploys the shipped file set straight into an `apps/` directory (local or over SSH); `make cp` does the same into a running container such as Nextcloud All-in-One. `OCC=1` wraps the sync into the full `occ app:disable → chown → occ app:enable` refresh cycle, so `info.xml` is re-read and migrations run. `make dist`, `make rsync` and `make cp` all deploy the very same staged file set — one source of truth, byte-for-byte what a release ships.

The full walkthrough — `TARGET` forms, remote SSH, `ENGINE`, `web_user`, the `-it`/TTY detail — lives in the install guide: **[Method 3: `make rsync`](https://github.com/ernolf/ncmake/wiki/Installation#-method-3--deploy-with-make-rsync)** and **[Method 4: `make cp`](https://github.com/ernolf/ncmake/wiki/Installation#-method-4--deploy-into-a-running-container-with-make-cp)**.

> [!TIP]
> That guide is written for the people who *install* your app rather than develop it, so every ncmake app can link its users straight to [[Installation]] and [keep its own README down to a couple of lines](https://github.com/ernolf/ncmake/wiki/Getting-started#-the-installation-section-for-your-apps-readme).
