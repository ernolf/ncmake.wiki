# 🧰 Build tools

ncmake does not bundle the frontend itself. `make build` runs `npm ci && npm run build`, and whatever the `build` script calls produces the assets. This page covers the bundlers Nextcloud apps actually use, how they compare on real apps, and what ncmake reads from each of them.

> [!TIP]
> **TL;DR:** webpack and vite build almost every app; rspack, esbuild and rsbuild a handful. On the App Store, vite builds take less than half the time of webpack builds and nearly all of them ship ES modules. ncmake reads the config of vite, webpack and rspack; for any other tool the analysers still measure the output, and `build-verify` falls back to `js/` and `css/`.

- [The tools in use](#-the-tools-in-use)
- [Measured on the App Store](#-measured-on-the-app-store)
- [Strengths and weaknesses](#-strengths-and-weaknesses)
- [The config ncmake reads per tool](#-the-config-ncmake-reads-per-tool)
- [Switching bundlers](#-switching-bundlers)

## 🗂️ The tools in use

583 App Store apps were measured with ncmake's own analysers in October 2026. 327 of them have a `build` script, and that script runs one of these:

| Tool | Apps | Shared base config |
|---|---|---|
| webpack | 157 | `@nextcloud/webpack-vue-config` |
| vite | 156 | `@nextcloud/vite-config` |
| esbuild | 5 | none |
| rspack | 4 | none |
| rsbuild | 1 | none |
| no bundler | 5 | none |

The tool is the one the `build` script runs, followed through `npm run`, `pnpm run` and `yarn run` into sub-scripts; one app runs two of them. *No bundler* is a placeholder script that only echoes a message, or a hand-written Node script. rollup, parcel, gulp and grunt did not appear as a build command.

- **webpack** is the long-standing bundler of the Nextcloud frontend, configured through `webpack.config.*`, mostly on top of `@nextcloud/webpack-vue-config`.
- **vite** is configured through `vite.config.*`, mostly on top of `@nextcloud/vite-config`.
- **rspack** is a webpack-compatible bundler written in Rust and reads a webpack-style config. The apps using it are Nextcloud apps, `calendar` and `spreed` among them.
- **esbuild** is a bundler written in Go, in these apps called with its options on the command line instead of a config file.
- **rsbuild** is a build tool on top of rspack.

## 📊 Measured on the App Store

Medians per tool from the same run. Build and `npm ci` are wall-clock times on one machine; the page size is the largest page of an app, gzip-compressed, as `bundle-report` measures it. The last three columns count the apps whose output has the property.

| Tool | Apps built | `npm run build` | `npm ci` | JS files | Largest page (gzip) | Own CSS files | Source maps | ES modules |
|---|---|---|---|---|---|---|---|---|
| webpack | 156 | 45.5 s | 95.4 s | 11 | 403 kB | 77 of 144 | 124 of 144 | 36 of 144 |
| vite | 150 | 18.6 s | 52.4 s | 5 | 215 kB | 107 of 149 | 129 of 149 | 147 of 149 |
| rspack | 4 | 18.3 s | 38.7 s | 102 | 502 kB | 1 of 3 | 3 of 3 | 2 of 3 |
| esbuild | 5 | 0.3 to 0.7 s | | 1 | 58 to 83 kB | | | |
| rsbuild | 1 | 6.1 s | | 9 | 505 kB | | | |

The groups consist of different apps. The vite apps tend to be younger, the webpack apps include the large long-lived ones, so a median here compares populations, not one app built twice. Where the gap is large, the direction holds anyway: build time, install time and the share of ES module output.

## ⚖️ Strengths and weaknesses

**webpack**

- \+ the most widespread setup, so most examples and existing Nextcloud apps use it
- \+ `@nextcloud/webpack-vue-config` covers the common Vue setup
- − the slowest build and the slowest install of the group
- − the output loads its chunks through the webpack runtime (`webpackChunk`, `__webpack_require__`) instead of `import`, which the analysers cannot see into

**vite**

- \+ less than half the build and install time of webpack
- \+ ES module output, so `bundle-report` follows the import graph file by file
- \+ fewer, smaller files per page, and more often stylesheets of their own
- \+ `@nextcloud/vite-config` sets `build.sourcemap`, which makes the per-package figures possible
- − a webpack config does not carry over; loaders and plugins have to be replaced

**rspack**

- \+ build time in the vite range with a webpack-style config
- − no Nextcloud base config
- − webpack's output format, with the same limits for the analysers

**esbuild**

- \+ the fastest by far, under one second
- \+ no config file needed
- − no Nextcloud base config
- − in the App Store only used for small apps with a single script

**rsbuild**

- \+ rspack's speed behind a higher-level config
- − its config is not read by ncmake, see below

## 🔍 The config ncmake reads per tool

Three targets deal with the bundler. [`build-verify`](https://github.com/ernolf/ncmake/wiki/Checkout-audit) takes the output directories from its config, [`build-audit`](https://github.com/ernolf/ncmake/wiki/Bundle-analysis#-what-the-audit-names) names the toolchain and follows the source the config resolves, and [`bundle-report`](https://github.com/ernolf/ncmake/wiki/Bundle-analysis) reads only the output and works the same with every tool.

| | vite | webpack | rspack | others |
|---|---|---|---|---|
| Config file | `vite.config.{js,mjs,cjs,ts}` | `webpack.config.{js,mjs,cjs,ts}` | `rspack.config.{js,mjs,cjs,ts}` | not read |
| Output directory | `build.outDir` | `output.path` | `output.path` | `js/` and `css/` |
| Aliases | `resolve.alias` | `resolve.alias` | `resolve.alias` | |
| Glob imports | `import.meta.glob` | `require.context` | `require.context` | |

A config the `build` script passes with `--config` or `-c` is read instead of the default name. The config is read as text, not run, so an output directory counts only where it is written out literally; a computed one, or one left to a shared base config, falls back on `js/` and `css/`. A vite config that sets `root:` leaves the output directory open, because `build.outDir` is then relative to that root.

For webpack and rspack output, both analysers report a [`non-esm`](https://github.com/ernolf/ncmake/wiki/Bundle-analysis#-the-report-and-its-findings) finding: the internal structure of such a file cannot be derived from the artefact, so each counts as one file. The sizes stay exact.

## 🔀 Switching bundlers

From webpack to vite, the usual route for a Nextcloud app is `@nextcloud/vite-config`. From webpack to rspack keeps the config largely as it is and mainly buys build time; the output format and what the analysers can see stay those of webpack. Either way, compare before and after:

```sh
make build && make bundle-report
make build-audit
make build-verify
```
