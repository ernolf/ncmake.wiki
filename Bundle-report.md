# 📉 Bundle report

`make bundle-report` answers one question: when a page of this app opens, what does the browser download, and what is it made of.

> [!TIP]
> **TL;DR** — `make dev-init` once per machine, then `make build && make bundle-report`. The default output is a verdict: the bytes per page, how the build splits between what every page loads and what one page loads, and the findings. `ARGS="--details"` adds the tables, `ARGS=--json` the machine-readable form, `make help-bundle-report` the full option list.

- [What it reads](#-what-it-reads)
- [How a page is measured](#-how-a-page-is-measured)
- [The verdict and its findings](#-the-verdict-and-its-findings)
- [Options](#-options)
- [Where the analyser lives](#-where-the-analyser-lives)
- [FAQ](#-faq)

## 🔍 What it reads

The built directories, and nothing else. The report never builds, never installs, never downloads a dependency and never touches `package.json`: it looks at the files your app actually ships. So the build comes first, and the report describes exactly that build:

```sh
make build
make bundle-report
```

The default directory is `js/`, the place ncmake apps put their compiled assets; a bare word in `ARGS` points it somewhere else (`ARGS=dist`). Stylesheets are looked for in the sibling `css/` directory unless `--css=` says otherwise.

## 🧮 How a page is measured

Every file in the asset directory that no other file there imports counts as an **entry**. From each entry the static import graph is followed to its closure, and that closure is what the browser fetches when the page opens. Files that are only reached through a dynamic import are reported apart, because they arrive later, when the code asks for them.

A split stylesheet has an import graph of its own: the file a page references holds nothing but `@import` lines pointing at the chunks. The stylesheet named after an entry is therefore resolved the same way and counted with it. **Entry plus stylesheet is one page** — the pairing your app makes in PHP with `addScript` and `addStyle`, and the unit the report is about.

Each file is compressed on its own, never concatenated, because each asset is its own HTTP response, and that is what the wire cost of a page is made of.

Where the build ships source maps, every delivered byte is charged back to the package and the module it came from, so the report can name the packages your bundle is actually made of and what each one costs. Attributed plus not attributable adds up to the file size exactly. Without maps the file and page sizes still hold, only the per-package breakdown is missing.

## 🧾 The verdict and its findings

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

Every finding names what it is derived from. Where the build output does not settle a question, the finding says so instead of guessing: which part of the shared bytes a given page truly needs does not follow from the build output, and neither does a root import whose barrel the bundler removed completely.

## 🎛️ Options

`ARGS` is passed to the analyser:

| `ARGS` | What it does |
|---|---|
| *(none)* | every entry of `js/` |
| `--details` | adds the per-file, per-package and per-module tables behind the verdict |
| `"--details --top=0"` | and no row limit in those tables |
| `--entry=main.mjs` | one entry only |
| `"--details --modules=@nextcloud/vue"` | that package broken down per module |
| `dist` | read `dist/` instead of `js/` |
| `--css=build/css` | stylesheets that do not live in the sibling `css/` |
| `--json` | the whole result, findings included, and nothing else |
| `--help` | the analyser's own option list |

```sh
make bundle-report ARGS="--details"
make bundle-report ARGS=--json > report.json
make help-bundle-report
```

With `--entry` the leftover check is skipped: a file that no reported page loads may well be loaded by an entry that was left out.

The hints the report prints name the command you typed, not a path inside the container, because the target hands its own invocation to the analyser.

## 📦 Where the analyser lives

Like the workflow manager, the bundle report is a **developer module**: `make dev-init` fetches `mk/bundle.mk` along with the others, and someone who only clones your app to build it never sees the target.

The analyser itself is a single dependency-free ESM file. It lives in the per-machine ncmake cache next to the `.mk` modules, is fetched on first use and refreshed on the same TTL and ETag terms as they are, and is mounted read-only at `/ncmake` into the throwaway Node container that runs it.

> [!IMPORTANT]
> Nothing is written into your app: no file to commit, no file to ignore, nothing for `make clean` to remove, and the host needs no Node toolchain.

With `RUNTIME=bare` the analyser runs from the cache path directly, with the host's own `node`. With no container runtime and no `bare`, the abort comes from the core, as for every other Node target.

## ❓ FAQ

**Does it need a bundler, a config or a plugin?** No. It reads the output directory, so it works the same whether the app is built with vite, webpack or anything else.

**Why is a package missing from the breakdown?** The breakdown comes from the source maps. If the build ships none, the sizes are still exact but nothing can be attributed.

**Can CI run it?** It is a reporting target, not a gate: it always exits 0 for a readable build, and the machine-readable form is `ARGS=--json`. The gate that fails a pull request over the root-import defect is [`lint-vue-imports`](https://github.com/ernolf/ncmake/wiki/Workflows#-the-workflows-ncmake-ships).
