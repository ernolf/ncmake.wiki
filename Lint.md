# 🛡️ Lint

The lint workflows of [ncmake-workflows](https://github.com/ernolf/ncmake-workflows) as make targets. Each target collects the same files, runs the same tool in the same version and fails where its workflow fails, so a finding shows on your machine before it shows in a public CI log. `make lint-actions` asks whether the workflows of the repository are valid, `make lint-actions-security` whether one of them can be attacked, and one target per template asks the same of shell scripts, Containerfiles, Markdown, YAML, PHP and plain web files; `make lint` runs every lint target. The lint-actions, lint-actions-security and lint-version workflows run these very targets on the runner.

> [!TIP]
> **TL;DR** — `make dev-init` once per machine, then `make lint` (the first run fetches each tool once). What fails the workflow is `[!]` and exits 1, what passes it is `[i]`. `ARGS=--details` adds the files a target checked, `ARGS=--json` the machine-readable form, `SARIF=<file>` on `make lint-actions-security` the form GitHub code scanning reads, `make help-<target>` the full option list of a target.

- [The targets](#-the-targets)
- [Which files they read](#-which-files-they-read)
- [What fails and what passes](#-what-fails-and-what-passes)
- [What lint-actions-security checks](#-what-lint-actions-security-checks)
- [Where the tools come from](#-where-the-tools-come-from)
- [make lint](#-make-lint)
- [Options](#-options)
- [FAQ](#-faq)

## 🎯 The targets

| Target | Tool | What it checks |
|---|---|---|
| `make lint-actions` | actionlint, with shellcheck over the `run:` scripts | whether every tracked workflow is valid |
| `make lint-actions-security` | zizmor | what makes a workflow or action definition attackable |
| `make lint-containerfiles` | hadolint, with shellcheck over every `RUN` | every tracked Containerfile and Dockerfile |
| `make lint-markdown` | markdownlint-cli2 | every tracked Markdown file |
| `make lint-php-syntax` | `php -l`, once per PHP version | the tracked PHP files outside `vendor/`, `node_modules/` and a path with `{{` |
| `make lint-shell` | shellcheck and the rule [`unset-local`](#-unset-local) | every tracked shell script |
| `make lint-version` | the analyser itself | the version of `package.json`, `composer.json` and `package-lock.json` against `appinfo/info.xml` |
| `make lint-vue-imports` | the analyser itself | imports of the `@nextcloud/vue` root in the tracked source files |
| `make lint-web` | ESLint, Stylelint and html-validate | the plain JavaScript, CSS and HTML of a repository without a `package.json` or `js/package.json` |
| `make lint-yaml` | yamllint | every tracked YAML file |
| `make lint` | all of the above | every target of the module, one after the other |
| `make lint-applicable` | none | which of the targets would find a tracked file to check, one per line |

Every target reads the checkout, writes nothing into it and needs no token. Each is named after the workflow of ncmake-workflows it mirrors, and `make workflows-update` installs the workflow of every target that would find a file to check where the repository lacks it, see [[Workflows]].

## 📂 Which files they read

The tracked files only, collected with `git ls-files` as the template collects them, so a file that is not committed is never checked; `node_modules/` and `vendor/` are left out where the template leaves them out. A repository without files of the kind passes. A directory that is not a git checkout is a failed run, exit 2.

A configuration of the tool in the repository wins, as it does on the runner. Without one, `lint-markdown`, `lint-web` and `lint-yaml` apply the default of their template, made for GitHub repositories (see [[Workflows]]). Which file names a tool takes for its configuration, and in which order it tries them, is generated data of ncmake, `data/tool-configs.json`, read from the source of the release the target runs.

- `lint-actions` lints every YAML file under `.github/workflows` and `.ncmake/workflows` and every YAML file with a `.properties.json` beside it, the form of a workflow template. It reads the repository's actionlint configuration; without one it declares the self-hosted runners of Nextcloud, as `data/github-runners.json` of ncmake names them, as known runner labels. actionlint runs shellcheck without the repository's shellcheck configuration, so `lint-actions` hands its `disable=` and `enable=` on to it: a `run:` script is judged by the rules `lint-shell` applies, and `disable=all` leaves shellcheck out. A shellcheck finding names the line and column it has in the workflow, and its code and severity are fields of the finding; for a folded or quoted `run:` value it keeps the line of the `run:` key and names its place in the script. Untrusted input in a `run:` script carries `"security": true` in the JSON, as the findings of `lint-actions-security` do.
- `lint-actions-security` reads what `lint-actions` reads and every `action.yml` or `action.yaml` outside `node_modules/` and `vendor/`, with the repository's zizmor configuration.
- `lint-shell` takes every `*.sh` and `*.bash`, and every other file whose shebang names sh, bash, dash or ksh. It reads the repository's shellcheck configuration.
- `lint-containerfiles` takes `Containerfile`, `Dockerfile`, `*.containerfile` and `*.dockerfile`, such as `Dockerfile.dev` or `app.Containerfile`. It reads the repository's hadolint configuration.
- `lint-markdown` and `lint-yaml` read the repository's configuration of markdownlint-cli2 and of yamllint.
- `lint-vue-imports` finds a static or dynamic import, a re-export, a `require` and a `vi.mock` or `jest.mock` of the root in `.vue`, `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts` and `.tsx` files. An entry point such as `@nextcloud/vue/components/NcButton` passes.
- `lint-version` compares `version` of `package.json` and `composer.json`, and `version` and `packages[""].version` of `package-lock.json`, with `<version>` of `appinfo/info.xml`, as written: `1.2.0-beta.1` is not `1.2.0-rc.1`. A version that differs is one finding, which names every place that states it. A file that states no version is not checked, and a repository without `appinfo/info.xml` passes. `make version` bumps them all in one step.
- `lint-web` passes a repository with a `package.json`, or with its frontend in `js/` and `js/package.json` there, which lints through its own scripts, and leaves out minified `*.min.js` and `*.min.css` and the output of a bundler (a `.map` or `.LICENSE.txt` beside the file, or `__webpack_require__` or a `sourceMappingURL` comment in it). Its default ESLint configuration gives `test/` and `tests/` the Node globals.
- `lint-php-syntax` checks the PHP versions of `PHP_VERSIONS`, of a `.php-version` file or the default, separated by spaces, commas or semicolons; a word that is not digits and dots is refused: `make lint-php-syntax PHP_VERSIONS="8.1 8.3"`. In an app the default is the PHP range its servers run on, the floor and the ceiling that `php-compat` derives from `appinfo/info.xml` and the `lib/versioncheck.php` of the servers; outside an app it is `8.2 8.4`.

## 🚦 What fails and what passes

`[!]` marks what fails the template and exits 1, `[i]` what passes it:

- every error of actionlint, every finding of shellcheck and of [`unset-local`](#-unset-local) in a shell script and every finding of `lint-version` and of `lint-vue-imports` is `[!]`; for `lint-version` that is a version that differs, a manifest that is not valid JSON and an `appinfo/info.xml` without a version
- a shellcheck finding in a `run:` script is `[!]` with the severity error or warning and `[i]` with info or style
- a warning of ESLint, Stylelint or markdownlint is `[i]`, an error `[!]`
- a warning of yamllint is `[i]`, unless the yamllint configuration sets `strict`
- a hadolint finding below its `failure-threshold` is `[i]`; the threshold is `info` unless the configuration sets one
- a parse or fatal error of `php -l` is `[!]` under the version that reports it, a warning or deprecation `[i]`; a line `php -l` prints about a file without one of those kinds, as when the parse runs out of memory, is `[!]` when php exits with an error. `php -l` runs without a memory limit, in the template as in the target
- zizmor: see [below](#-what-lint-actions-security-checks)

Each finding names the file, the line, the rule and the page of the rule, which says how to fix it or how to ignore it.

## 🧷 unset-local

In a script that runs `set -u`, `local x` without a value leaves `x` unset. Every path that reads `x` before it assigns it ends the script with `x: unbound variable`. shellcheck has no check for this, so a branch added later breaks the script at run time while every check is green.

`lint-shell` therefore asks for a value at every declaration of such a script:

```sh
local dir="" tgz=""      # not: local dir tgz
local -a args=()         # not: local -a args
```

- It applies to `local`, `declare` and `typeset` in a script that runs `set -u`, `set -o nounset` or a combination such as `set -euo pipefail`. A script without it is not checked.
- `local -` saves the shell options and declares no variable; `declare -p`, `-f` and `-F` print. None of them is a finding.
- A here-document body, a comment or quoted text is no declaration.

A variable that is meant to stay unset, because the script asks with `${x+x}` whether it is set, takes the directive on the line before, with the reason, as a shellcheck finding takes `# shellcheck disable=`:

```sh
# ncmake disable=unset-local -- the caller tells set from empty with ${mode+x}
local mode
```

## 🔐 What lint-actions-security checks

[zizmor](https://docs.zizmor.sh) reads GitHub Actions workflows for what makes them attackable: `pull_request_target` or `workflow_run` running the code of a pull request, `${{ github.event.* }}` expanded into `run:`, an action not pinned to a commit, permissions broader than the job needs, credentials that `actions/checkout` leaves behind, cache poisoning in a release workflow. It runs offline, so it needs no token and reads nothing but the checkout, and it reads the repository's own `.github/zizmor.yml` or `zizmor.yml` when there is one, as it does on the runner.

Findings of medium and high severity are `[!]` and exit 1, as they fail the workflow; low and informational ones are `[i]`. Each names the file and line, the severity and confidence zizmor gives it, and the page of the zizmor audit, which says how to fix the finding or how to ignore it. A finding the repository's configuration or an inline `# zizmor: ignore[...]` ignores is left out.

Each finding also says whether its audit describes an attack or hardening, as the audit table `lib/actions-security-audits.json` of ncmake sorts every audit of the zizmor release. An attack is a path into the repository, its secrets or what it releases, such as a template injection or a dangerous trigger, and only it is security. Hardening narrows what a compromise elsewhere could reach, such as an action not pinned to a commit or a token scope broader than the job needs; it keeps its level and still fails the check. An audit the table does not know yet counts as an attack, and the smoke workflow of ncmake fails until it is sorted.

## 📦 Where the tools come from

`make dev-init` fetches `mk/lint.mk` along with the other developer modules. Which release of a tool runs, and the digest it is checked against, is generated data of ncmake, `data/tools.json`, which the daily data update moves to the newest release of each tool, in a pull request that is merged only after a review of that release ([[How ncmake understands your app]]). Offline before that file was first fetched, a target that needs a tool stops and says so.

| Tools | Source | Check |
|---|---|---|
| actionlint, shellcheck, hadolint, zizmor | the Linux binary of the GitHub release, for x86_64 or aarch64 | the sha256 digest GitHub publishes for the asset |
| yamllint, with pathspec and PyYAML | the source distributions from PyPI, run on the Python of the analysers' Node image without pip | the sha256 digest PyPI publishes for the file |
| markdownlint-cli2, ESLint, Stylelint, html-validate | npm, installed in the analysers' container | the integrity the registry records for the version `data/tools.json` names |
| `php -l` | the image `docker.io/library/php:<version>-cli-alpine`, one per version | — |

All but PHP are kept in `tools/` of the per-machine ncmake cache, fetched once per version and mounted read-only into the throwaway Node container of the analysers, next to the analyser itself, so the host needs none of them and nothing is written into the checkout. A newer version replaces the older one once no ncmake container runs. `make cache-clean` lists the fetched tools as entries of their own. The image `ghcr.io/zizmorcore/zizmor` is not used: on an older x86-64 CPU its binary stops with an illegal instruction, while the release binary runs.

With `RUNTIME=bare` the tools run on the host directly. An npm package whose `engines.node` the host's Node does not meet stops the run with that range, and `lint-php-syntax` runs the host's `php<version>`, or its `php` when that is the version, and reports a version it has neither for as not run. A configuration of the repository finds the npm packages of `lint-markdown` and `lint-web` as it does in the container, whether it imports them, requires them or, for Stylelint, extends them; a package of the checkout's own `node_modules/` wins, and nothing is written into the checkout.

## 🧺 make lint

`make lint` runs every lint target of the module, one after the other, each in a make of its own and the way it runs alone. A target that fails does not keep the next one from running, and `make lint` fails when one failed. `ARGS`, `JSON=` and `SARIF=` belong to a single target, and `make lint` refuses them.

## ⚙️ Options

| Option | Targets | What it does |
|---|---|---|
| `ARGS=--details` | every `lint-*` | lists the files that were checked |
| `ARGS=--files` | every `lint-*` | lists the files the target would check, and runs no tool |
| `ARGS=--json` | every `lint-*` | the full result as JSON, nothing else |
| `JSON=<file>` | every `lint-*` | the report as usual, and the JSON in `<file>` from the same run |
| `PHP_VERSIONS="<versions>"` | `lint-php-syntax` | the PHP versions to check, instead of `.php-version` or the default |
| `ARGS=--persona=pedantic` | `lint-actions-security` | zizmor's code smells as well; `auditor` shows everything, `regular` is the default |
| `SARIF=<file>` | `lint-actions-security` | the report as usual, and the findings as SARIF in `<file>`, for GitHub code scanning |

A finding of `lint-actions-security` carries `"security": true` in the JSON only when its audit describes an attack, see [What lint-actions-security checks](#-what-lint-actions-security-checks). The JSON and the SARIF file can lie outside the checkout; each is replaced only once it is complete, and a run that stops on an error writes neither.

## ❓ FAQ

**Does my app need the workflows for this?** No. The targets check whatever the repository has, installed by ncmake or not.

**Why the release binaries and not a package manager?** They are the builds the projects publish, each checked against the digest its publisher records, and they need nothing on the host. The same files run on the runner.

**How do I ignore a finding I accept?** As the tool documents it on the page each finding links: for zizmor an inline `# zizmor: ignore[<audit>]` comment or an entry in its configuration, for shellcheck a `# shellcheck disable=<code>` directive or its configuration, for the others their configuration. The targets read all of them.

**Why does `lint-web` pass my app?** An app with a `package.json`, at the root or in `js/`, lints its JavaScript and CSS through its own scripts, `lint-eslint` among them; `lint-web` is for a repository that ships plain web files without a build.
