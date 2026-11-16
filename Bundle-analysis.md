# 📉 Bundle analysis

Two targets on one set of measurements. `make bundle-report` says what a browser downloads when a page of this app opens and what those bytes are made of; `make build-audit` says why the bundle is that size, priced in the same bytes.

> [!TIP]
> **TL;DR** — `make dev-init` once per machine, then `make build && make bundle-report` for what ships and `make build-audit` for what the checkout does to make it that size. Both print a verdict with findings; `ARGS="--details"` adds the tables, `ARGS=--json` the machine-readable form, `make help-bundle-report` and `make help-build-audit` the full option lists.

- [What the two targets read](#-what-the-two-targets-read)
- [How a page is measured](#-how-a-page-is-measured)
- [The report and its findings](#-the-report-and-its-findings)
- [What the audit names](#-what-the-audit-names)
- [Options](#-options)
- [Where the analysers live](#-where-the-analysers-live)
- [FAQ](#-faq)

## 🔍 What the two targets read

`bundle-report` reads the built directories, and nothing else. The report never builds, never installs, never downloads a dependency and never touches `package.json`: it looks at the files your app actually ships. So the build comes first, and the report describes exactly that build:

```sh
make build
make bundle-report
```

The default directory is `js/`, the place ncmake apps put their compiled assets; a bare word in `ARGS` points it somewhere else (`ARGS=dist`). Stylesheets are looked for in the sibling `css/` directory unless `--css=` says otherwise.

## 🧮 How a page is measured

Every file in the asset directory that no other file there imports counts as an **entry**. From each entry the static import graph is followed to its closure, and that closure is what the browser fetches when the page opens. Files that are only reached through a dynamic import are reported apart, because they arrive later, when the code asks for them.

A split stylesheet has an import graph of its own: the file a page references holds nothing but `@import` lines pointing at the chunks. The stylesheet named after an entry is therefore resolved the same way and counted with it. **Entry plus stylesheet is one page** — the pairing your app makes in PHP with `addScript` and `addStyle`, and the unit the report is about.

Each file is compressed on its own, never concatenated, because each asset is its own HTTP response, and that is what the wire cost of a page is made of.

Where the build ships source maps, every delivered byte is charged back to the package and the module it came from, so the report can name the packages your bundle is actually made of and what each one costs. The lazy chunks of a page are charged the same way and reported apart from the page. What no mapping covers goes to the owner its code shows by itself: the **glue** the bundler writes (chunk imports and exports, module wrappers, comments), a file of the neighbouring package, of the app, or of the bundler and its plugins, the CSS a plugin injects through JavaScript, compiled Vue code between two pieces of the same component. What none of these owns is **unattributed**, and every piece of it is a finding with its file and byte offset. Attributed plus unattributed adds up to the file size exactly. Without maps the file and page sizes still hold, and the per-package breakdown holds only what the code shows by itself.

`build-audit` reads the other half, the one that never ships: the bundler config, `package.json` and the source under `src/`, all in `js/` for a frontend there. It prices what it finds there in the bytes the build delivers, through the same measurement and the same source maps, so a finding comes with your own numbers rather than a general claim about bundlers. Without a build output the source-side findings still hold and the audit names the figures it is missing, which makes it useful on a fresh checkout. It builds nothing, installs nothing and reads no network either, unless `PROVE=1` asks it to check a [known toolchain defect](#-known-toolchain-defects).

## 🧾 The report and its findings

The default output is a verdict, not a dump. It gives the bytes per page, then how the build splits between the bytes **every** page loads and the bytes a **single** page loads, then the findings:

| Marker | Meaning |
|---|---|
| `[!]` | worth changing |
| `[i]` | worth knowing |
| `[ok]` | looked for, nothing found |

What it looks for:

- **a package root that carries code** — the package was pulled in as a whole rather than through the paths actually used, which is the same defect [`lint-vue-imports`](https://github.com/ernolf/ncmake/wiki/Workflows#-the-workflows-ncmake-ships) gates in the source
- **a module delivered more than once inside one page** — the same code paid for twice
- **a file that belongs to no page of this build** — how the leftover of an earlier build shows up; the finding says in each case why the file belongs to no page
- **bytes without an owner** — the unattributed pieces, the largest ten with file, byte offset, the module before them and the start of their code, so a construct the analyser does not know yet shows up as a place in a file

Every finding names what it is derived from. Where the build output does not settle a question, the finding says so instead of guessing: which part of the shared bytes a given page truly needs does not follow from the build output, and neither does a root import whose barrel the bundler removed completely.

## 🧪 What the audit names

`build-audit` is kept to what the app itself can change:

- **the toolchain the checkout is built with**, read from the config files and the declared packages, each with the version the lock file resolves it to
- **whether the build emits source maps**, without which nobody can say what the bundle consists of
- **a page that arrives as one chunk**, which only a dynamic import in the source splits
- **every package the source imports by its root**, with the names that import takes and what the build delivers of that package, because only a package that arrives in several modules has anything a per-module import could leave out
- **moment, or a set of statically bound date-fns locales**, where the source is what pulls them in
- **a global the server sets for the old frontend**, `OC.*`, `t()` and `n()`, read in `src/` where an `@nextcloud` package has the function or the server marks it deprecated, with that package, the deprecation and the last major that still has it. Which globals the server sets, from which package and since when deprecated, is data, `data/nextcloud-frontend.json`, read from `core/src/OC/index.js` and `core/src/globals.js` of each stable branch. A `t` or `n` the file imports or declares is no global
- **the framework the delivered packages are written against**, Vue 2 or Vue 3, React and the like, with the version `node_modules` holds and the delivered packages that belong to it, and every other delivered library with its version. A framework is a package a delivered package requires as a non-optional peer; the versions are those of the copies the source maps name, so they need the build to have run. Where a known toolchain defect leaves the maps short, they come from the `.license` files beside the chunks instead
- **a known toolchain defect the build shows**, with the versions the lock file holds, what the defect does, the version that fixes it and where it is tracked upstream

What the bundler or a library decides on its own — how vite cuts its chunks, that a component library ships its translation catalogue whole — is measured and tabled under `--details` instead of dressed up as a verdict: a finding the app cannot act on is noise.

### 🐞 Known toolchain defects

A bundler plugin can be broken in a way that leaves the source maps short of what the build delivers. The app still runs as built, but every package the maps miss is missing from the libraries and frameworks the audit names. Without knowing the defect, the audit would report a smaller app than the one that ships.

The defects known to cause this are data, not code: `lib/build-defects.json` in ncmake. Each entry names the package, the versions it is broken in, what it does, the version that fixes it and where it is tracked upstream. An entry applies where the lock file of the app holds an affected version and the build shows the symptom, for example a source map that misses a quarter of the packages the `.license` file beside its chunk names. The audit then reports the defect as `[i]` and takes the frameworks and libraries, with their versions, from the `.license` files. The byte figures stay those of the maps. A defect that no toolchain an app can still have is affected by is removed from the list, and the audit no longer looks for it.

`PROVE=1` checks whether the versions the entry names fix the defect for this app:

```sh
make build-audit PROVE=1
```

It copies the tracked files of the checkout into the temporary directory of the container, sets those versions in `package.json` where the app declares the packages, installs, builds on the app's Node line and checks the symptom again on the chunks of that build. The finding then says fixed, not fixed, or that the copy does not build, with the first error line. That takes the network and as long as an install and a build. The checkout is not changed, and the copy is removed afterwards.

## 🎛️ Options

`ARGS` is passed to the analyser. For `bundle-report`:

| `ARGS` | What it does |
|---|---|
| *(none)* | every entry of `js/` |
| `‑‑details` | adds the per-file, per-package and per-module tables behind the verdict |
| `"‑‑details ‑‑top=0"` | and no row limit in those tables |
| `‑‑entry=main.mjs` | one entry only |
| `"‑‑details ‑‑modules=@nextcloud/vue"` | that package broken down per module |
| `dist` | read `dist/` instead of `js/` |
| `‑‑css=build/css` | stylesheets that do not live in the sibling `css/` |
| `‑‑json` | the whole result, findings included, and nothing else |
| `‑‑help` | the analyser's own option list |

```sh
make bundle-report ARGS="--details"
make bundle-report ARGS=--json > report.json
make bundle-report JSON=report.json
make help-bundle-report
```

For `build-audit`:

| `ARGS` | What it does |
|---|---|
| *(none)* | this checkout, `src/` against `js/` |
| `‑‑details` | adds the tables behind the findings, including what the bundler decided on its own |
| `"‑‑details ‑‑top=0"` | and no row limit in those tables |
| `‑‑build=dist` | built assets in `dist/` instead of `js/` |
| `‑‑src=srcjs` | source outside `src/` |
| `‑‑prove` | for a known toolchain defect the build shows, build a throwaway copy with the versions that fix it; the same as `PROVE=1` |
| `‑‑json` | the whole result, findings included, and nothing else |
| `‑‑help` | the analyser's own option list |

With `--entry` the leftover check is skipped: a file that no reported page loads may well be loaded by an entry that was left out.

For both targets, `JSON=<file>` writes the JSON of `ARGS=--json` to `<file>` as well, from the same run, and the report is printed as without it. The file can lie outside the app; it is replaced once the run is complete, and a run that stops on an error writes none.

The hints the report prints name the command you typed, not a path inside the container, because the target hands its own invocation to the analyser.

## 📦 Where the analysers live

Like the workflow manager, the bundle analysis is a **developer module**: `make dev-init` fetches `mk/bundle.mk` along with the others, and someone who only clones your app to build it never sees the targets.

The analysers themselves are dependency-free ESM files that share their measuring core, so both count the same way. They live in the per-machine ncmake cache next to the `.mk` modules, are fetched on first use and refreshed on the same TTL and ETag terms as they are, and are mounted read-only at `/ncmake` into the throwaway Node container that runs them. The fetch happens only when one of the targets is on the command line.

> [!IMPORTANT]
> Nothing is written into your app: no file to commit, no file to ignore, nothing for `make clean` to remove, and the host needs no Node toolchain.

With `RUNTIME=bare` the analyser runs from the cache path directly, with the host's own `node`. With no container runtime and no `bare`, the abort comes from the core, as for every other Node target.

## ❓ FAQ

**Does it need a bundler, a config or a plugin?** No. It reads the output directory, so it works the same whether the app is built with vite, webpack or anything else. [Build tools](https://github.com/ernolf/ncmake/wiki/Build-tools) compares the bundlers in use and lists what `build-audit` reads from each config.

**Why is a package missing from the breakdown?** The breakdown comes from the source maps. If the build ships none, the sizes are still exact, but only what the code shows by itself can be attributed: the glue of the bundler and the code of the bundler and its plugins.

**Do I need both?** `bundle-report` tells you what a page costs, `build-audit` tells you what in the checkout makes it cost that. The audit is the one to run when a report finding needs a cause, and the only one that says anything at all on a checkout that was never built.

**Can CI run it?** Both are reporting targets, not gates: it always exits 0 for a readable build, and the machine-readable form is `ARGS=--json`, or `JSON=<file>` beside the report. The gate that fails a pull request over the root-import defect is [`lint-vue-imports`](https://github.com/ernolf/ncmake/wiki/Workflows#-the-workflows-ncmake-ships).
