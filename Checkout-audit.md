# 🔎 Checkout audit

Ten targets on the checkout itself, not on what it ships. `make consistency-audit` holds the statements the metadata makes against each other; `make build-verify` asks whether the build output committed to the repository comes from the source beside it; `make changelog-lint` asks whether the App Store finds this release in the changelog; `make php-compat` asks whether the app runs on the PHP versions its servers run it on; `make install-test` asks whether the packaged app installs and runs on a real server; `make runtime-audit` asks whether its routes, commands, jobs and settings work there; `make profile` asks what it costs the requests of that server, against the server without it and its previous release; `make deps-audit` asks whether a dependency that ships has a published vulnerability, or a licence the app cannot ship it under; `make php-audit` asks what the PHP source of the app has, and whether the server can load and run it the way the developer manual describes; `make secrets-audit` asks whether a key or a token is in what ships, or in the history.

> [!TIP]
> **TL;DR** — `make dev-init` once per machine, then `make consistency-audit` (a second, metadata only), `make build-verify` (minutes: it installs and builds the checkout twice, outside your app), `make changelog-lint` (a second; `make tag` runs it before its confirmation), `make php-compat` (after `make build`; it runs one build image per PHP version it checks, pulled on first use), `make install-test` (after `make build`; a minute per server, each an image of about 1.6 GB), `make runtime-audit` (after `make build`; minutes per server, on the same images), `make profile` (after `make build`; minutes, on the highest declared server with a Redis beside it), `make deps-audit` (seconds; it asks the package managers' audits, so it needs the network), `make php-audit` (it parses the PHP source in the build image of the PHP floor; nothing of the app runs) and `make secrets-audit` (seconds; `make tag` and `make dist` run it on what ships). Each prints a verdict with findings; `ARGS="--details"` adds the tables where a target has them, `ARGS=--json` the machine-readable form, `make help-<target>` the full option list.

- [What consistency-audit checks](#-what-consistency-audit-checks)
- [What build-verify does](#-what-build-verify-does)
- [What changelog-lint checks](#-what-changelog-lint-checks)
- [What php-compat checks](#-what-php-compat-checks)
- [What install-test checks](#-what-install-test-checks)
- [What runtime-audit checks](#-what-runtime-audit-checks)
- [What profile measures](#-what-profile-measures)
- [What deps-audit checks](#-what-deps-audit-checks)
- [The licences of the dependencies](#-the-licences-of-the-dependencies)
- [The licence table](#-the-licence-table)
- [What php-audit checks](#-what-php-audit-checks)
- [What secrets-audit checks](#-what-secrets-audit-checks)
- [Options](#-options)
- [Where the analysers live](#-where-the-analysers-live)
- [FAQ](#-faq)

## 🧾 What consistency-audit checks

An app states the same fact in several files, and each file is valid on its own. A linter checks one file against a rule and cannot see any of that; the audit holds the files against each other and reports where they disagree:

- the version in `appinfo/info.xml` against the one in `package.json`, in `composer.json` and in the two root entries of `package-lock.json`, where they state one, compared as written. A difference is a `[!]` finding that names `make version`, which bumps the three manifests and re-syncs the lockfile in one step, and the [`lint-version` workflow](Workflows#-the-workflows-ncmake-ships), which fails a push or a pull request on it
- the PHP floor in `info.xml` against `composer.json`. A lower floor in `info.xml` is a `[!]` finding: the server enables the app on a PHP below the composer floor, where the packages resolved for that floor may not run. A lower floor in `composer.json` is a note that names the version to raise it to, since the server does not enable the app below `min-version` and `make build` resolves `vendor/` on that floor or above
- every PHP extension that `composer.json` or a package in `composer.lock` requires against the `<lib>` entries in `info.xml`, unless every maintained Nextcloud server requires it in its own `composer.json` or in the list "Required PHP Modules" of the admin manual, or PHP has it built in
- the Node version in `package.json` against `.nvmrc` and against the installed workflows
- the scripts of `package.json` against the workflows under `.github/workflows/`, see [below](#-the-scripts-and-the-workflows)

The second half is what a release needs and a checkout can be missing:

- the `<repository>` and `<bugs>` links, the only way from a published release back to the project; without `<repository>` the finding also names `<website>`, which may lead to the source
- a `<nextcloud>` range that names servers that exist and reaches no further than the [App Store publishing rules](https://docs.nextcloud.com/server/latest/developer_manual/app_publishing_maintenance/publishing.html) allow at the time of the release: the newest released major plus one
- an app name in `<name>` without Nextcloud in it, which those rules demand as well
- an `<id>` the App Store takes: lower-case letters, digits and underscores, starting with a letter and not ending with an underscore. Another id is a `[!]` finding, and the only report of it: every target of make that needs the id stops on it with `SKIPPED:` and names this audit
- an `engines.node` that admits a Node line the release can be built on. ncmake picks the build Node from the [Node.js release schedule](https://github.com/nodejs/Release), and the audit picks it the same way. A range that admits only end-of-life lines is a `[!]` finding that names the line the release is built on, the date it reached end of life and the oldest line still maintained. A range that admits no line released so far is one as well, with the first line it admits and its start date, since make then falls back to the newest LTS line, which the range does not admit. So is a range that admits no LTS line, with the date the first line it admits enters LTS: a contributor on the current LTS cannot build the app
- a lockfile, and one rather than two
- a licence stated the same way everywhere
- a linter that a script calls while no configuration for it is in the tree
- a directory the code reads at run time that the shipped file set leaves out: the PHP that ships reaches it through `__DIR__`, or the frontend through `linkTo` or `generateFilePath` with the app id. The build and the packing pass without it, and the app fails later, in the one code path that reads it. The report names the first place that reads each such directory and the `keep_extra` line in `ncmake.mk` that ships it. In an ncmake app it is a `[!]` finding; in any other app it is a note on what adopting ncmake would need, since such an app packs its own file set. The shipped file set is the one make hands in, `keep_extra` included; the analyser run without it leaves the check out and says so in an `[i]`

### ⚙️ The scripts and the workflows

A workflow names a script of `package.json` by its name, and nothing checks the two against each other until the job runs:

| id | level | when |
|---|---|---|
| `workflow-script-missing` | `[!]` | a workflow runs `npm run <script>` (or `pnpm run`, `yarn run`, `npm test`) and `package.json` does not declare it. The job fails on every run, whatever the change. A call with `--if-present` is optional and not named |
| `workflow-package-manager` | `[!]` | a workflow installs with `npm ci` while the lockfile is `pnpm-lock.yaml` or `yarn.lock`, or with another package manager than the one of the lockfile. The job then does not run on the tree the lockfile pins |
| `script-without-workflow` | `[i]` | a script that a template of `make workflows-install` runs, such as `lint`, `stylelint` or `test`, while no installed workflow does. The finding names the template and `make workflows-install W=<template>` |
| `script-names` | `[i]` | a script rebuilds on every change or makes a development build under another name than `watch` or `dev`, the names the [Developer Manual](https://docs.nextcloud.com/server/latest/developer_manual/digging_deeper/npm.html) gives them, such as `serve` or `build:dev` |

The first two read every file under `.github/workflows/`, since GitHub runs them all. A template counts as installed when `.github/workflows/.ncmake-workflows.json` lists it or a file of its name is there. Which template runs which script is generated data of ncmake, `data/workflow-scripts.json`, read from the templates of [ncmake-workflows](https://github.com/ernolf/ncmake-workflows) and of [nextcloud/.github](https://github.com/nextcloud/.github/tree/master/workflow-templates); without it `script-without-workflow` says the scripts were not held against the templates.

### 🔗 The links of the App Store listing

The audit asks whether each link of the App Store listing in `info.xml` answers: `<website>`, `<bugs>`, `<repository>`, the `<user>`, `<admin>` and `<developer>` links of `<documentation>`, every `<screenshot>` with its `small-thumbnail`, and `<donation>`. A moved wiki, a renamed repository or a screenshot on a deleted branch leaves a listing with dead links, and nothing else tells the maintainer. It sends one `HEAD` per link, a `GET` where a server refuses `HEAD`, follows redirects itself, asks each URL once per run and waits at most 10 seconds:

| id | level | when |
|---|---|---|
| `link-dead` | `[!]` | the link answers 404 or 410, its host does not resolve, or it is no http(s) URL |
| `screenshot-not-image` | `[!]` | a `<screenshot>` is not served as `image/*`, such as the page of a `github.com/.../blob/...` URL instead of the file on `raw.githubusercontent.com` |
| `link-error` | `[i]` | another 4xx or a 5xx, a timeout, a refused connection or a redirect loop: it may be temporary, or a server that refuses requests without a browser |
| `link-redirect` | `[i]` | a permanent redirect (301 or 308), with the address to write instead. A move that only drops `.git` or a trailing slash is the same address and not named, since `<repository>` states the git URL |
| `link-insecure` | `[i]` | an `http://` link the server does not move to https, while the same address answers over `https://` |
| `link-pending` | `[i]` | a screenshot pinned to a release tag of the app's own repository, which `make version` moves along ([[App Store screenshots]]), whose tag does not exist yet and whose file is in the working tree; it answers once the tag is pushed. Without the file it is `link-dead` |
| `link-unchecked` | `[i]` | the run reads no network, `NO_NETWORK=1`, or not one link answered at all |

A tag the checkout lacks but origin has, as in a shallow clone, answers and is checked like any other link. `NO_NETWORK=1` leaves the links unchecked, and the report says so.

### 🙈 Ignore files

Some findings are known and meant to stay, such as a short donation address that redirects. The checkout says so in a file under `.ncmake/ignore/<target>/`, named after the id of the finding. One entry per line; `#` at the start of a line or after a space starts a comment, so a REUSE header fits:

```
# .ncmake/ignore/consistency-audit/link-redirect
# SPDX-FileCopyrightText: 2026 Jane Doe
# SPDX-License-Identifier: AGPL-3.0-or-later
https://PayPal.Me/jane    # the short address is the one we hand out
```

| file | entry | left out |
|---|---|---|
| `.ncmake/ignore/consistency-audit/link-redirect` | a URL as `info.xml` states it | its permanent redirect |
| `.ncmake/ignore/consistency-audit/link-error` | a URL as `info.xml` states it | its error or timeout, for a server that refuses requests without a browser |

A listed link that is dead is still `link-dead`. The findings that read a file name it. `.gitleaksignore` stays where gitleaks reads it, in the root.

### 🎨 The icon in the app list

From Nextcloud 34 on, the app list does not show the app icon as an image. It inlines the SVG, removes fill declarations from it first and fills what is left without one with the text colour. An icon that looks right everywhere else can then draw differently there, and only there. Where `<nextcloud max-version>` reaches such a major, the audit reads the icon the server picks from `img/` as the list draws it:

| id | level | when |
|---|---|---|
| `app-icon-inline` | `[!]` | a shape without a fill that the list fills, an outline then becoming a solid shape; a fill inside a `<mask>` or `<pattern>`, which the list removes; shapes of different colours that all become the text colour. Each with the element and its line |
| `app-icon-inline` | `[ok]` | the icon keeps its look in the list |

`style="fill:none"` survives what the list removes, `fill="none"` does not. Which majors inline the icon, which files the server tries and what it removes is generated data of ncmake, `data/nextcloud-app-icon.json`, read from the server's sources.

It also names the build file make reads: of `GNUmakefile`, `makefile` and `Makefile`, only the first one present. It warns when that file hides an ncmake stub or copy, so that no ncmake target exists, and points a stub still committed as `Makefile` or `makefile` to `git mv <name> GNUmakefile`.

Each of those is reported once, with the reason it matters, and never as a score. What the checkout does not state is named as not stated instead of being guessed at. What the audit goes by about the world outside comes from the generated data of ncmake (see [[How ncmake understands your app]]): the oldest Nextcloud major still maintained, from the Maintenance and Release Schedule of nextcloud/server, the newest released major, the highest major among the release tags `vX.Y.Z` of nextcloud/server (a beta or rc tag is no release), the major nextcloud/server develops on master, from its `version.php`, and, for an app with a `package.json`, the Node.js release schedule. A `<nextcloud max-version>` beyond master names servers nobody has run the app on; one beyond the newest release plus one breaks the publishing rules, which happens while the next major is branched and not yet released. Either is a `[!]` finding, and so is a `min-version` beyond master, a release no server installs; a `min-version` above the newest release that master reaches is a release for the major in development and no finding. Below the oldest maintained major, the data holds the oldest major that still receives fixes, the lowest whose stable branch had a pull request merged within the last twelve months that automation did not open. A `min-version` from that major on is named `[i]`: that major receives security backports only for Nextcloud Enterprise customers and is not meant for use beyond that. A `min-version` below it is named `[i]` as a major that has ended and receives no patches at all. A `max-version` below the oldest maintained major is `[i]` from that major on and `[!]` below it. The report says where each value came from; where the data cannot be read, offline before its first fetch, the comparisons that need it are named as not made. Which files count as the configuration of ESLint, Stylelint, Psalm, PHPUnit and PHP-CS-Fixer is generated data too, `data/tool-configs.json`, taken from the source of each tool; without it those tools are named as not checked. The licences of `package.json` and `composer.json` are held against the SPDX licence list, `data/spdx-licenses.json`: an id SPDX marks deprecated is named with the id that replaced it, and without the list a licence is shown as written and named as not held against it.

It reads metadata only: no build, no install, no dependency tree, no bytes, and from the network besides the values above only the links. That makes it useful on a fresh clone, and on an app that never heard of ncmake.

## 🧪 What build-verify does

It copies the tracked files into a scratch tree outside the app, installs the locked dependencies there, runs the build — twice — and compares what came out against what the checkout carries.

What it compares is where the build writes. Where the bundler config names that directory, `output.path` in a webpack or rspack config or `build.outDir` in a vite config, that directory counts, together with `js/` or `css/` only where git ignores them. A committed `js/` next to a config that writes to `dist/` is then the app's source. The config is read as text, not run, so a path counts only where the config writes it out literally, as a string or as `path.resolve(__dirname, 'dist')`. A computed one, or a config that leaves the output to a shared base config such as `@nextcloud/webpack-vue-config`, falls back on `js/` and `css/`. `ARGS=--build=<dir>` overrides both.

Source files can sit in an output directory as well, next to what the build writes there. They are told apart by what refers to them: a relative import, a name the bundler config maps to a directory through `resolve.alias`, a `require.context` in webpack, an `import.meta.glob` in vite, or a name the app loads the file by in its PHP code, its templates or `info.xml`.

Twice, because a single build cannot tell the two answers apart. A file that differs after one build was either built from another source or is written differently every time, and only a second build separates them: what both builds wrote byte for byte the same way is what this source produces, so a difference against the checkout is the checkout's. A file the two builds disagree on is named and gets no verdict, because no build reproduces it. The second build runs in another directory, so output that depends on where the build ran counts as not reproducible too. `ARGS=--once` builds once and states the open question instead of answering it.

A difference both builds reproduce means the output in the checkout was built from another source, and `make build` is the remedy. Where git ignores the output and `make build` has just run on this working tree, that cannot be the reason: `ARGS=--fresh` says so, and the same difference then reads as a build that depends on something a fresh clone does not have, or on the directory it ran in. That output is a build of this source in another directory as well: where it matches the first build on every file name and every byte but build metadata, it stands in for the second build, which then does not run.

Hashed file names are paired by content, so `app-3f9c1a2b.mjs` and `app-8b20de41.mjs` are read as one file under two names, and a reference that carries the hash counts as build metadata rather than a difference. A source map is compared as the map it is: what it was compiled from decides, the directory it records its sources under does not.

An initialized submodule is source like the app's own, so its tracked files are copied too. One the checkout has not initialized cannot be, and when the build then fails, the report names the submodule and says the build could not be verified, rather than blame the app for source the rebuild never had. `git submodule update --init` fetches it.

The scratch tree is a git repository with the `HEAD` and the tags of the checkout, and git lists exactly the files copied into it, so a build that runs `git ls-files` or `git describe` gets the answers a fresh clone gives. For an app below the top of its repository, as `apps/<id>` of a monorepo, the clone is of that top, and git names the app's files as it does from the app's directory. The build output stays out of the tree, so `git describe --dirty` reports it as dirty.

In a container the analyser runs on `lib_node_image` with the newest LTS line like every other one, so an `engines.node` that admits only Node 14 or 16 cannot keep it from loading. The build steps run on the Node line the app declares all the same: the directory of that line from nodejs.org, the one `make build` runs on, is mounted read-only beside it, and its `bin` goes first on `PATH` for the build steps alone. For a `node_image` of your own, its `/usr/local`, where the Node images keep node, npm and corepack, is copied out of a container that is created from that image and never started, and mounted in its place. An app on an end-of-life Node line is rebuilt like any other, and the runtime line of the report names the Node the build ran on.

The checkout is read and never written to — the build output in it stays where it is, nothing is installed into it, and the scratch tree is removed again.

> [!IMPORTANT]
> This is the one analyser that installs and builds, so it needs the network and takes minutes rather than a second. Where it runs it needs git and npm: in a container `lib_node_image` brings git and the mounted Node line the npm, with `RUNTIME=bare` the host brings both.

## 📜 What changelog-lint checks

The App Store takes the changelog of a release from the tarball and nowhere else. It reads exactly two kinds of file there:

| File | Read as |
|---|---|
| `CHANGELOG.md` | English |
| `CHANGELOG.<code>.md` | one per language of the store's list, such as `CHANGELOG.de.md` or `CHANGELOG.pt-br.md` |

Each is decoded as UTF-8, and what the store shows is the section under the heading that names the version in `appinfo/info.xml`: a line that begins with `## 1.2.3`, `## [1.2.3]` or `## v1.2.3`. A version with a `-` is a pre-release and is read from `## [Unreleased]`, as a nightly is. Whatever the store does not find, the release is published without, and nothing reports it.

A tagged pre-release is a release of its own all the same, and `changelog-lint` holds it to the section that names it, `## [1.2.3-rc.1]`, as `make changelog` writes it. The store shows that section on the page of the stable `1.2.3`, below that release's own section. On the page of the pre-release itself it shows `## [Unreleased]`; the lint reports that with `[i]` and does not demand it.

`changelog-lint` repeats that reading on the checkout, with the rules of the App Store's release parser:

- `[!]` no `CHANGELOG.md`
- `[!]` a name that differs only in its spelling (`changelog.md`, `CHANGELOG.MD`, `CHANGELOG.De.md`, `CHANGELOG.pt_BR.md`), together with the `git mv` that fixes it
- `[!]` a language code the store does not know, or one it leaves out of its list, as it does `en-au` and `en-gb`
- `[!]` a file that is not valid UTF-8
- `[!]` a changelog without a section for this version, or with an empty one; a byte order mark that hides the heading on the first line is named as the reason
- `[i]` a pre-release, whose own page on the store shows the Unreleased section instead of its section
- `[i]` a changelog under a name the store never reads (`CHANGES.md`, `HISTORY.md`, `CHANGELOG`)
- `[i]` a `CHANGELOG.en.md`, which the store reads as English after `CHANGELOG.md` and in its place
- `[ok]` the number of lines the store shows, per language

The store's language list is generated data of ncmake, `data/appstore.json`, taken from the store's source and the Django release it runs on; where it cannot be read, a `CHANGELOG.<code>.md` is an `[i]` that names it unchecked. ncmake ships `CHANGELOG.md` and every `CHANGELOG.*.md`, each with its `.license` sidecar (see [[Building and packaging]]). `make changelog` writes the English section; a translation is written by hand.

Unlike `consistency-audit` and `build-verify`, `changelog-lint` exits 1 on a `[!]` finding. `make tag` runs it before its confirmation and refuses on that exit code; `make tag NO_CHANGELOG_LINT=1` tags regardless (see [[Releasing]]). Elsewhere the exit code stops a chain of commands, or fails a CI job, which holds a merge back only where branch protection makes it a required check.

## 🐘 What php-compat checks

A Nextcloud server states the PHP versions it runs on in its `lib/versioncheck.php`, and the app states the servers it runs on in `appinfo/info.xml`. Between the two lies every PHP the app meets in the field. `make build` resolves the dependencies on the lowest of them, so a package that requires a PHP below the highest one installs without complaint, and a file that does not parse on another PHP does not show either, until a server runs it. `php-compat` checks two of them:

| PHP | What it is |
|---|---|
| the floor | the PHP `make build` resolves against: `<php min-version>`, raised to the floor of the newest end-of-life Nextcloud major (see [[How ncmake understands your app]]) |
| the ceiling | the newest PHP minor that the server of `<nextcloud max-version>` runs on, read from its stable branch, or from master for a major without one; a higher `<php max-version>` raises it, but no further than the ceiling of master |

`PHP=all` checks every minor in between as well.

A `<php max-version>` above the ceiling of master runs once more, apart from these, on the PHP ahead of master: in `ghcr.io/ernolf/ncmake-php:<minor>-next`. `NEXT=1` runs `ghcr.io/ernolf/ncmake-php:next`, the newest of those minors, for an app that does not declare it.

Each runs in the build image of that minor, `ghcr.io/ernolf/ncmake-php:<minor>`, which carries the extensions a Nextcloud server offers, and does two things there:

- `composer check-platform-reqs --no-dev`: whether every installed package, and the app's own `composer.json`, accepts this PHP
- `php -l` over `appinfo/`, `lib/`, `templates/` and `vendor/`: whether every PHP file that ships parses on this PHP, and what this PHP reports as deprecated in it. The lint loads no extension, since a parse calls none, and sets no memory limit, since nothing executes. It runs as many PHP processes as the runtime has processors and, from PHP 8.3 on, lints 64 files per process

Beside the runs, and without a container of its own, it reads every `require`, `require_once`, `include` and `include_once` of a shipped PHP file. A path that starts at `__DIR__` or `dirname(__FILE__)`, joined with string literals, names one file, and that file has to ship: it is resolved against the files `make stage` takes from the checkout, after `keep_extra` and `.nextcloudignore`. A `require` of a file the release leaves out stops every server that loads it. Three kinds of path are counted, not checked: one that leaves the app, such as the server's own `base.php`; a plain literal, which PHP looks up along `include_path`; and one built at run time, which only the server decides.

The findings:

- `[!]` a `<php max-version>` below the ceiling: a server on a newer PHP refuses to enable the app
- `[!]` a `<php max-version>` above the ceiling of master: no server runs that PHP yet, so nobody has checked the app on it, and once a server allows it, it enables the app there. Like a `<nextcloud max-version>` above master in `consistency-audit`, the declaration is the finding, not a run that could not be checked
- `[!]` a package, or the app, that requires a PHP the check ran on does not meet, named by the exact PHP of the run. A bound such as `<=8.5` is explained: composer reads it as `<=8.5.0`, which leaves out every later release of 8.5, and `<8.6` admits the whole minor
- `[!]` a shipped PHP file that does not parse
- `[!]` a `require` or `include` with a fixed path whose file does not ship: ship it (`keep_extra` in `ncmake.mk`, or a line less in `.nextcloudignore`), or guard it with `is_file()`
- `[!]` a PHP version that could not be checked, an image that could not be pulled for instance
- `[i]` a deprecation or warning while parsing, grouped by package; `--details` lists every file
- `[i]` an extension the build image lacks, which depends on how a server builds its PHP rather than on the app
- `[i]` a file of a dev package in `vendor/`, which `make build` does not ship
- `[i]` no `vendor/` and no `composer.lock`, so composer had nothing to check
- `[i]` an include after an `is_file()`, `file_exists()` or `is_readable()` of the same path, which the app meant to be optional
- `[i]` an include inside a package in `vendor/` whose file does not ship; it matters only if the app loads that file of the package
- `[i]` an include of a file in `vendor/` before `make build` installed it
- `[ok]` the PHP versions checked, and how many files parse on them
- `[ok]` how many includes with a fixed path name a shipped file, and how many were counted, not checked

The run ahead of master prepares the app; it does not show that a server runs it. Its findings carry a `php-next-` id and are named after the exact PHP, for example `8.6.0RC3`, and a `[!]` among them is reported as `[i]`, so they never change the exit code. A `php-next` finding states whether that PHP has a release yet, and `php-max-above-master` says the same, or that the `-next` image could not be run. A `-next` image whose PHP master already allows is reported as `php-next-none` and left out.

It reads what is installed, so run it after `make build`: then `vendor/` holds what ships. Without `vendor/`, composer reads `composer.lock`, and only the files of the app are linted. The output of each run stays in `build/php-compat/<minor>`, that of the run ahead of master in `build/php-compat/next`. It exits 1 on a `[!]` finding, so a CI job that runs it after `make build` fails on it. With `RUNTIME=bare` it runs on the PHP of the host, once per minor, and says that it did; the run ahead of master needs its image, so it is left out, and the output says so.

## 🧪 What install-test checks

Every other check reads the checkout. None of them shows what happens when a server loads the package: an app that ships without a file it requires, a `vendor/` left out of the tarball for example, enables without a word and logs an error on every request. `install-test` installs what `make dist` packs on a real server and reads the log of that server.

The server is an image, `ghcr.io/ernolf/ncmake-server:<major>`, published by [ncmake-images](https://github.com/ernolf/ncmake-images) for every maintained major and for master: the release tarball of the major, or the daily one of master, installed on SQLite, on the newest PHP the major runs on. Two servers run, the lowest and the highest major of `<nextcloud min-version>` and `max-version` that an image exists for. Declared majors below the lowest image are named, not installed.

The database is the one `<dependencies><database>` allows. Nextcloud refuses an app that does not name the database the server runs on.

| `<database>` of the app | The server runs on |
|---|---|
| none, or sqlite among them | SQLite, as the image is installed |
| pgsql and not sqlite | PostgreSQL: the server is installed anew on `ghcr.io/nextcloud-releases/aio-postgresql` beside it, whose network the server shares, or that of the Redis container where one runs, and which is removed with its volume after the run |
| only mysql or oci | nothing: `[i]` the app cannot be tested on the images |

Where the app needs Redis, each server runs beside it, as for `profile`: the unchanged image `aio-redis` of Nextcloud All-in-One (`profile_redis_image`), in a container whose network the server shares, and the PostgreSQL container too where the app runs on it. Neither publishes a port. The server looks for Redis on 127.0.0.1:6379 when `config.php` names none, so an app that asks the server for Redis, as `notify_push` does for its queue, finds it there; the caches and the file locking of the server stay where the image has them. A server that does not reach Redis stops with `[!]` `install-stopped`; the error of the last check is in `redis.err`, the status and the log of the Redis container in `redis.log`.

| The app needs Redis where | `redis=` in `build/install-test/range` |
|---|---|
| `info.xml` names `<lib>redis</lib>` | `lib` |
| the inventory of `make php-audit`, which runs first, has a use of the extension redis, guarded or not | `code` |
| neither: no Redis runs | empty |

With `TARBALL=`, `php-audit` reads the tarball, not the checkout: a copy of the unpacked tree in `build/install-tarball/audit/`, so that the tree the server installs stays as the tarball has it.

The PHP of each server is the newest its major runs on. Where it is above `<php max-version>`, Nextcloud refuses the app: `[!]`, the app is not fit for that server as it declares itself. The run then raises max-version in the copy of the app to the PHP of the server and goes on, so the finding says whether the code runs there anyway and the declaration only lags behind. Where the app does not enable even so, it runs once more on `ncmake-server:<major>-php<minor>`, the same server on the PHP of max-version, and the finding holds what that run found.

An app can use the classes of another app, `OCA\Impersonate\…` for example, and `info.xml` has no way to name that app: the test server does not have it, and what fails for it is no fault of the app. Where an error of the run names a class of `OCA\<X>` that the server does not have, the run looks in the App Store for the app of that namespace: the id that `<X>` stands for, lowercased, or with `_` before each inner capital, and its newest stable release that allows that server, and its PHP where one does. The tarball is checked for that namespace in its `info.xml`, copied into `custom_apps` and enabled before the app, and the run starts once more, up to three times for apps the previous one brought to light. What it found and what it could not stays in `build/install-test/deps/<tag>/`. Everything the missing apps cause is one `[i]` finding, which names the apps, the namespaces no app of the App Store stands for and the log entries behind it; the requests, the cron run and the log entries it covers are no findings of their own.

On each server:

1. the staged app is copied into `custom_apps` and enabled with `occ app:enable`
2. the server answers requests as its admin: the login page, the dashboard, the files app, the user and admin settings, the page of the app, the OCS capabilities and WebDAV
3. `cron.php` runs once
4. `nextcloud.log` is read

| Finding | When |
|---|---|
| `[!]` | `occ app:enable` fails, or the app is not enabled afterwards |
| `[!]` | a request is answered with a server error (5xx) |
| `[!]` | `cron.php` fails |
| `[!]` | the log has an entry of level 3 (error) or higher that names the app: logged for it, or with a path in `custom_apps/<app id>/` |
| `[!]` | the server refuses the app for its `<php max-version>` |
| `[!]` | the server could not be installed on PostgreSQL |
| `[i]` | an entry of that level that does not name the app |
| `[i]` | the app names only databases the images do not run on |
| `[i]` | the app needs an app the server does not have: fetched from the App Store, or found nowhere |

`PHPUNIT=1` runs the PHPUnit suite of the app on each server as well, after `nextcloud.log` is read, so what the tests log is no finding of the install. The suite needs what the stage leaves out, `tests/`, the configuration and the dev dependencies: the checkout is copied into `build/install-test/phpunit/` and `composer install` runs there as `make composer ARGS=install` runs it, so PHPUnit is the app's own, from `vendor-bin/phpunit` or `require-dev`. That copy takes the place of the app in `custom_apps/<app id>/`, where `tests/bootstrap.php` of an app expects it. The configuration is the one the `test:unit` script of `composer.json` names, otherwise the first configuration file PHPUnit looks for, in the root or in `tests/`: the names of `phpunit` in `data/tool-configs.json`. `COVERAGE=1` implies `PHPUNIT=1` and switches pcov of the server on; `coverage.xml` (Clover) and `coverage/` (HTML) stay in `build/install-test/<tag>/`. Without it the suite runs with `--no-coverage`: a `<coverage>` report of the configuration would only yield the PHPUnit warning "No code coverage driver available", and PHPUnit exits 1 on its own warnings by default. A tarball ships no tests, so `TARBALL=` takes neither.

| Finding | When |
|---|---|
| `[!]` | the suite fails: a test fails or errs, or PHPUnit does not finish |
| `[!]` | the app has a PHPUnit configuration, and `composer install` brings no PHPUnit |
| `[i]` | the app has no PHPUnit configuration, so no suite ran |
| `[ok]` | the suite passes, with the number of tests and, with `COVERAGE=1`, the share of lines covered |

`TARBALL=` installs a release tarball instead of the stage, a file or an https URL, the one the App Store ships for example. What a release ships can differ from the checkout, and only the shipped bytes show a file it lacks. Nothing is staged then: the id and the majors come from the `appinfo/info.xml` in the tarball, which must hold exactly one directory, and the JSON names `"source": "tarball"` and the file. It runs without a checkout as well, `make -f <ncmake Makefile> install-test TARBALL=...`; in the checkout of another app it stops.

The container publishes no port, the requests come from inside it, and it is removed after the run. What each run left stays in `build/install-test/<tag>/`: the output of `occ` and `cron.php`, the status of each request, `nextcloud.log` and the output of the web server, with `PHPUNIT=1` also `phpunit.txt` and `junit.xml`. It exits 1 on a `[!]` finding. It needs podman or docker; `RUNTIME=bare` has no server to start. Where a build output that ships is missing, or the `<id>` of `info.xml` is no valid app id, it stops with `SKIPPED:`, as `runtime-audit` does: `make build` and `make consistency-audit` report those.

## 🧪 What runtime-audit checks

Enabling an app proves that it installs. Its pages, endpoints, commands, jobs, setup checks and settings are loaded only when they are used. `runtime-audit` uses them on the same servers as `install-test`, and reads the log for each step.

It runs `make php-audit` first. Its inventory has every route, command, background job, setup check, settings form and capability of the app. On each server, at log level 0:

1. the staged app is copied into `custom_apps` and enabled; where it is a newer release of an app the server ships, the server asks for `occ upgrade`, and it runs
2. every route is requested once without credentials, and once as a user, or as the admin where the route declares neither `NoAdminRequired` nor `PublicPage`; a POST, PUT or PATCH carries `{}` with `Content-Type: application/json`, as a client sends it
3. every command the app adds, a hidden one too, runs with `--help`, every background job in the namespace of the app once with `occ background-job:execute --force-execute <id>`
4. `occ setupchecks` runs, the settings pages of the app answer the admin, and the capabilities and a PROPFIND with `Depth: 1` are requested
5. the app is disabled and enabled again

An app the server ships is disabled before the server is read without it. One of `alwaysEnabled` in `core/shipped.json` the server refuses to disable, and what it registers is there before it comes: its settings forms are looked for among all the server loads, the settings pages requested are those of its namespace, its commands and capabilities are not told apart from those of the server, and step 5 is left out. `[i]` `always-enabled` says so.

The database, Redis where the app needs it and the PHP cap of the app are the ones `install-test` chooses: `[!]` `php-max-below-server` where the server refuses the max-version of the app, `[!]` `server-stopped` where the server could not be installed on PostgreSQL or does not reach Redis, `[i]` `server-db-untestable` for an app that names only mysql or oci. The apps it needs from the App Store are fetched the same way, into `build/runtime-audit/deps/<tag>/`; what their absence causes, a route, a command or a job that fails or is not loaded, and the log entries behind it, is the one `[i]` finding `needs-app`, and the server gets no `[ok]` then. Where reading the errors of a run failed, `[i]` `needs-app-unknown` says so, with the error of PHP from `missing.err` in the directory of the run.

Route parameters are not guessed. A parameter is filled from the defaults of the route, or from `runtime_params` in `ncmake.mk`:

```make
runtime_params = id=1 token=abc
```

A route with a parameter left over is not requested.

`occ router:match` names the route the server matches each request to, from Nextcloud 31 on. A request can miss its route: another route comes first for the path, or a value of the path breaks a requirement of the route and nothing matches, and then the router answers 404 with the error page of core, or 405 for a verb the path does not take. No code of the app runs then, so no finding of the route counts its status.

| Finding | When |
|---|---|
| `[!]` `enable-failed` | `occ app:enable` fails |
| `[!]` `upgrade-failed` | the `occ upgrade` the server asks for fails |
| `[!]` `route-not-registered` | a route of the inventory is not in `occ router:list` |
| `[!]` `route-server-error` | a route answers with a server error, or not at all |
| `[!]` `controller-not-built` | the server cannot build what the controller of a route needs |
| `[!]` `route-open` | a route without `PublicPage` answers 2xx without credentials |
| `[!]` `command-list-failed` | `occ list` fails once the app is enabled, with its exit code and what it printed; the commands are then neither counted nor run |
| `[!]` `command-not-registered`, `command-failed` | `occ` lists fewer new commands, the hidden ones counted, than `info.xml` has that are not disabled, or `--help` fails |
| `[!]` `job-list-failed` | `occ background-job:list` fails once the app is enabled, with its exit code and what it printed; the jobs are then neither counted nor run |
| `[!]` `job-not-listed`, `job-failed` | a job of `info.xml` is not in `occ background-job:list`, or it fails |
| `[!]` `setupcheck-not-listed`, `setupcheck-failed` | a setup check the app registers is not listed, or it throws |
| `[!]` `settings-not-loaded`, `settings-failed` | a settings form of `info.xml` is not loaded and the server gives no reason, or its section is not listed while another server of the run shows it, or its page answers no 200; class names are compared without regard to case, and a form only for delegation (`<admin-delegation>`) counts as loaded |
| `[!]` `capabilities-failed`, `dav-failed`, `repair-failed` | the capabilities, WebDAV, or disabling and enabling again fail |
| `[!]` `log-errors` | an entry of level 3 or higher that no finding above reports |
| `[!]` `log-long-transaction` | a transaction that took longer than 1s |
| `[!]` `log-deadlock` | a deadlock, or a locked database |
| `[i]` `route-parameter-missing` | a route answers 500 only because the request has no value for a parameter outside the path, and its type allows no `null`; from Nextcloud 33 on, the server answers 400 where the parameter stands on the line of the method name |
| `[i]` `log-dirty-reads` | "dirty table reads": a read after a write in one request, of a query the app built; it matters only with a read replica |
| `[i]` `log-environment` | an error about what the test server lacks: `LocalServerException`, a failed connection or name lookup, a rate limit, "not configured" |
| `[i]` `log-dirty-reads-server` | "dirty table reads" of a query the server builds, in its files cache for one, while the app only calls its API |
| `[i]` `log-deprecations` | a PHP deprecation |
| `[i]` `routes-skipped` | routes not requested for want of a parameter value |
| `[i]` `route-unreached` | a request reaches another route or none, with the route it reaches; not for a route `route-not-registered` reports |
| `[i]` `routes-not-listed`, `routes-not-matched` | `occ router:list` and `occ router:match` give no answer, as before Nextcloud 31, or only `occ router:match` does not |
| `[i]` `command-disabled` | a command of `info.xml` returns false from `isEnabled()` on the server, and the console leaves it out; it is not counted as missing |
| `[i]` `settings-hidden` | a settings form of `info.xml` returns null from `getSection()` on the server, which hides it |
| `[i]` `settings-section-missing` | a settings form of `info.xml` names a section the server does not list, and no other server of the run shows it |
| `[i]` `capability-not-listed` | the app registers a capability, and no new key appears |
| `[i]` `always-enabled` | the server refuses to disable the app (`alwaysEnabled` in `core/shipped.json`): its commands and capabilities are not told apart from those of the server, and it is not disabled and enabled again |
| `[ok]` | nothing of the above |

A log entry counts when its `app` field is the app, or a file or a class of its trace is. The finding names the step that logged it and the frame in the app. `route-open` carries `"security": true` in the JSON, like the findings of `php-audit`.

The report has a table per server: each route with its status without credentials and as the user or the admin, and in `reached` whether the request reached it: `yes`, the route it reached instead, `no route`, or `-` where `occ router:match` gave no answer. The JSON holds per server, under `"runs"`, each route it requested with verb, path, the controller it calls (`"target"`), the user, whether it is a public page, both statuses, whether the server registers it, the route the server matched the request to (`"matched"`, `null` for none), whether that is the route (`"reached"`, `null` without an answer) and its log entries, and every step with its result and log entries; `"skipped"` holds the routes not requested, each with verb, path, `"target"`, `"public"` and the parameters `"missing"` a value. It is written to `build/reports/runtime-audit.{txt,json}`; what each run left stays in `build/runtime-audit/<tag>/`. It exits 0 with findings. It needs podman or docker.

## ⏱️ What profile measures

`runtime-audit` asks whether the app works; `profile` asks what it costs. An app that hooks into every request (a listener, a middleware, a capability, a share provider) makes requests slower that are not its own, and nothing fails.

It runs `make php-audit` first, then starts the highest major the app declares from `ncmake-server`, with nextcloud/profiler enabled, the server in debug mode, which the profiler requires, and its caches and file locking on Redis: the unchanged image `aio-redis` of Nextcloud All-in-One, in a container whose network the server shares. Neither publishes a port. Three phases run in the same container:

| Phase | The server |
|---|---|
| `base` | without the app; an app the server ships is disabled, one of `alwaysEnabled` in `core/shipped.json` the server refuses to disable stays with the release the server ships |
| `previous` | with the previous release of the app |
| `app` | with the staged app, installed over the previous release as an update would, with `occ upgrade` where the server asks for it; a copy with the version of the previous release, as the head of a pull request mostly has, counts as an update of it. Apache then restarts and Redis is emptied, so no request runs the code or the routes the previous release left cached |

Each phase sends its requests twice to warm up, then `profile_rounds` times (default 5) to count. The requests that are not the app's: PROPFIND with `Depth: 1` on the files of the admin and on a folder of 200 files, PUT, GET and DELETE of a file, the dashboard, and the OCS capabilities and user. `status.php` is not among them: the profiler records nothing for it. With the app come its GET routes, their parameters filled from `runtime_params` as for `runtime-audit`, and the requests `profile_requests` names, sent as the admin:

```make
profile_requests = GET /index.php/apps/myapp/ GET /ocs/v2.php/apps/myapp/api/v1/items
```

The previous release is the tarball or the URL `PREVIOUS` names, or the newest release below this version in the App Store catalogue; a pre-release counts only when this version is one. `PREVIOUS=none` leaves the phase out.

What counts are the queries, the cache operations and the events of each request, never times. The server does other work now and then besides a request, which only adds, so each figure is the lowest of the rounds, and a difference counts where both sides reached their lowest in two rounds or more, or where it is larger than the spread of the rounds. Times and memory are shown; no finding rests on them.

| Finding | When |
|---|---|
| `[!]` `queries-added` | the app adds queries to a request that is not its own, at least one with a frame of the app in the backtrace; the finding shows the SQL and that frame |
| `[!]` `status-changed` | a request that is not the app's answers otherwise with the app |
| `[!]` `query-duplicate` | a request runs the same query with the same parameters twice, from the app |
| `[!]` `query-repeated` | a request runs the same query with 5 or more different parameters, from the app |
| `[!]` `queries-added-since` | a request has more queries than with the previous release, with a frame of the app; a route only one of the two releases has is not compared |
| `[!]` `request-broken-since` | a request fails worse than with the previous release: with an error where there was none, or with a server error where there was a client error |
| `[!]` `request-unprofiled` | the server recorded no profile for a request with the app, so nothing of it was measured |
| `[!]` `server-not-run`, `server-stopped`, `enable-failed` | the server did not start, did not reach Redis (the error of the last check is in `redis.err`, the status and the log of the Redis container in `redis.log`), or the app does not enable |
| `[!]` `requests-odd` | `profile_requests` is no list of `<VERB> <path>` pairs |
| `[i]` `queries-shifted`, `queries-shifted-since` | a request has more queries, none with a frame of the app: the server runs them in another request once the app is enabled, as with a lazy load of its config, and that request shows fewer |
| `[i]` `cache-added` | the app adds cache operations to a request that is not its own |
| `[i]` `previous-none`, `previous-not-enabled` | no previous release, or it does not enable on this server |
| `[i]` `always-enabled` | the server refuses to disable the app (`alwaysEnabled` in `core/shipped.json`): `base` has the release the server ships, so the requests that are not the app’s compare that release with the staged app |
| `[i]` `routes-skipped`, `routes-not-get` | routes not measured: a parameter without a value, or no GET |
| `[i]` `route-unreached` | `occ router:match` finds another route for a request of the app than the one it was sent for, or none: its figures are those of that route, or of the 404 or 405 of the server |
| `[i]` `profile-unstable` | a request reached its lowest query count in one round only |
| `[i]` `server-none` | no server image for a major the app declares |
| `[ok]` | nothing of the above |

A status is what curl received, also for a request the server recorded no profile for; `status-changed` and `request-broken-since` compare those. The previous release gets the requests of the staged app too and answers a route it does not have with 404, so a route the app adds is no `request-broken-since`. That 404 runs the error page of core, whose queries are not those of the route. Each phase asks `occ router:match` which route each request reaches; a request with a route in only one of the two releases stays out of the comparison of queries with the previous release and out of its table.

The report has a table per server: the requests that are not the app's without and with it, the app's own requests with `reached` (`yes`, the route reached instead or for a request of `profile_requests`, `no route`, or `-` without an answer), the requests from the previous release to this one, and the requests without a profile per phase with their status. It is written to `build/reports/profile.{txt,json}`; what each run left stays in `build/profile/<tag>/`, per phase and round the queries with their parameters and frame, the cache operations, and the status of each request, and per phase the route of each request. It exits 0 with findings. It needs podman or docker.

## 🛡️ What deps-audit checks

A release ships the runtime packages of `composer.lock` in `vendor/` and the production packages of the npm lock file bundled into `js/`. An advisory published for one of them concerns the release, whether or not the app's own code is at fault. `deps-audit` asks the package managers' own audits about exactly those packages, with dev dependencies, build tools and test frameworks left out:

| Lock file | Audit | Where it runs |
|---|---|---|
| `composer.lock` | `composer audit --locked --no-dev` | the build image of the PHP floor, `ghcr.io/ernolf/ncmake-php:<floor>` |
| `package-lock.json`, `npm-shrinkwrap.json` | `npm audit --omit=dev` | the Node line the app declares |
| `pnpm-lock.yaml` | `pnpm audit --prod` | the same, pnpm through corepack |
| `yarn.lock` of Yarn 2 and later | `yarn npm audit --environment production --recursive` | the same, yarn through corepack; without `--recursive` it reports the direct dependencies only |
| `yarn.lock` of Yarn 1 | `yarn audit --groups dependencies` | the same |

A second audit of each lock file takes in the dev dependencies as well: `composer audit --locked`, `npm audit`, `pnpm audit`, `yarn npm audit --recursive` or, for Yarn 1, `yarn audit`. What it finds beyond the first builds or tests the app and does not ship; it gets the same advisories, verdict and update as a shipped package, as `[i]`.

Each vulnerable package is one finding with its advisories, the highest severity among them and the first released version above the locked one that fixes all of them. Whether the declared constraints let an update reach that version decides which:

- `[!]` `vulnerable-dependency`: the constraints allow the fixed version, and the update command the finding names is enough, `make composer ARGS="update <package> --with-dependencies"` or `make npm ARGS="update <package>"`
- `[!]` `vulnerable-dependency-pinned`: a constraint excludes it. Where the constraint belongs to a package further up, the finding names the update that lifts that package to a release that lets the fix in, or for npm the override that does, see below. What neither reaches, it names as the constraint to widen and who declares it: `composer.json`, `package.json` or the package further up. Where a release the constraints allow fixes some of the advisories, the finding names that one too, and the update reaches it now
- `[i]` `vulnerable-dependency-not-bundled`: an npm package that is in the lock file, not in the bundle; see below
- `[i]` `vulnerable-dependency-dev`: a dev dependency, found by the second audit only, with the verdict of the two above
- `[i]` `abandoned-dependency`: composer reports the package as abandoned, with the replacement its maintainers suggest
- `[i]` `audit-unavailable`: the advisory source did not answer. The report says that nothing of that lock file was checked, or none of its dev dependencies when only the second audit failed, rather than report no finding
- `[i]` `lock-missing`: `composer.json` or `package.json` has dependencies, but there is no lock file to audit
- `[ok]` no shipped package has a published advisory

composer decides the constraint question itself, with `composer why-not`. For npm the ranges come from `package-lock.json`, which records each dependent with the range it declares, or from `yarn.lock`, which records the ranges; `pnpm-lock.yaml` records only those of `package.json`, so for a package further down a pnpm finding says that it could not tell. `composer audit` reads the `audit.ignore` of `composer.json`, so an advisory the app has assessed and accepted stays out.

A constraint of a package further up, its holder, often moves with the holder's own releases. So for each holder that excludes the fix, `deps-audit` looks for a newer release of it within the holder's own constraints that lets the fix in:

| Lock file | How | What the finding names |
|---|---|---|
| `composer.lock` | `composer update --dry-run --with-dependencies` over the holders and the package | the holders it lifts and the version the package gets |
| `package-lock.json` | the manifests of the holder's releases in the registry; a holder of the holder whose range the new release leaves is lifted with it, so a family of packages that pin each other exactly moves as one | the holders to lift, then, where that is not enough, an override |

An override is npm's own way past a holder: an entry `"<holder>@<version>": { "<package>": "^<fix>" }` in the `overrides` of `package.json` moves the package below that one holder release and nowhere else. `deps-audit` names one only where the fix lies within the major of the locked version, every copy of the package below the holder takes it within its major, `package.json` does not require the package itself and the app's own `overrides` do not name the package or the holder. Where a newer release of the holder pins the package to a release still below the fix, the finding names that lift and the override after it. A fix in another major is never forced: that is a constraint to widen, the maintainer's decision. pnpm and yarn get no lift or override.

Not every production package of the npm lock file reaches the bundle: the server-side half of a framework, the Node half of an HTTP client or a build tool listed as a regular dependency never does. Where the build output is there, after `make build` or committed, and carries source maps or the `.license` files beside its chunks, the packages they name are the ones the bundle holds, as for the [[Bundle analysis]]. A package that one of them names can carry another one inlined in a prebuilt file of its own, so what such a package requires in the lock file counts as bundled too. A vulnerable npm package that neither names, and that no package they name requires, is `[i]` `vulnerable-dependency-not-bundled`, with the same advisories and the same fix. Both sources can miss a package, so it may ship all the same, and the finding stays a security finding. Without a build output, or without either source in it, every production package counts as shipped. composer is not affected: `vendor/` ships whole.

The JSON names the packages the build output names, under `bundle.packages` of the npm lock file. `ARGS=--bundle=<file>` reads them from the JSON of an earlier run of the same release in place of the build output, so an audit with today's advisories needs no build. The file has to lie in the checkout.

Every vulnerability finding carries `"security": true` in the JSON, with the severity, the fixed version, `step` (the release within the constraints that fixes some of the advisories, or `null`), `reach` (the release the lifts and overrides let in, or `null`), `holders` (each `name`, `version` and the `to` it is lifted to), `overrides` (each `key`, `package` and `range`) and every advisory, and the npm ones `"bundled"`: `true`, `false`, or `null` without a source to tell. The report is written to `build/reports/deps-audit.txt` and `build/reports/deps-audit.json`, the raw output of the audits stays in `build/deps-audit`, and the exit code is 0 with or without findings: the gate is the lint-deps workflow of [ncmake-workflows](https://github.com/ernolf/ncmake-workflows), with a severity threshold of its own and a schedule, because an advisory published tomorrow concerns today's release. It reads the lock files, not `vendor/` or `node_modules/`, so it runs on a fresh clone; the build output only tells what the bundle holds. It needs the network for the advisories and the released versions; with `RUNTIME=bare` composer, npm and corepack run on the host.

`NO_ADVISORIES=1` (or `ARGS=--no-advisories`) leaves the vulnerabilities out, for a run whose output is public. No npm audit runs, `composer audit` keeps only the abandoned packages of what ships, the dev dependencies are not audited, and `build/deps-audit`, the report and the JSON say nothing about an advisory. The `[ok]` above goes as well, since its absence would name the vulnerable apps; every app gets the same `[i]` `advisories-unchecked` in its place, and the JSON has `"advisories": false`. The licences and the abandoned packages are checked as without it.

`FIX=1` writes the lock files, and the `overrides` of `package.json`. For every vulnerable package whose fixed release the declared constraints do not exclude, `vulnerable-dependency`, `vulnerable-dependency-not-bundled` and `vulnerable-dependency-dev`, and for every one whose finding names holders to lift or an override, it runs the update the finding names, one per package manager over all its packages and holders, as `make npm` and `make composer` run them, composer with `PHP=min`. An override goes into `package.json` before the update; one of that shape whose `<holder>@<version>` no package in `package-lock.json` matches any more does nothing and is removed again. A lifted holder can let in a release that an override then lifts to the fix, so the audit and the updates repeat until a round plans nothing the rounds before it did, at most five times, and only the last report is printed. What only a wider constraint or a new major lets in stays; where the finding names a release within the constraints that fixes some of the advisories, the update reaches that one all the same. Over all the rounds, three files in `build/reports` list what happened:

| File | One line per | Columns |
|---|---|---|
| `deps-audit-fix.txt` | package the updates aimed at | manager, package, locked version, the release that fixes every advisory or else the one the update reaches |
| `deps-audit-holders.txt` | holder lifted with it | manager, holder, locked version, new version, package |
| `deps-audit-overrides.txt` | override written or removed | `set <holder>@<version> <package> <range>` or `drop <holder>@<version>` |

`FIX=1` does not go together with `NO_ADVISORIES=1`. The `deps-updater` workflow of [ncmake-workflows](https://github.com/ernolf/ncmake-workflows) runs it every day on the default branch and the `stable*` branches and opens a pull request with the result, see [[Workflows]].

`COMMIT=1` runs from `main` or a `stable*` branch, puts the rounds on the branch `ncmake/deps/audit-fix` and commits the manifests and lock files they changed, one bullet per line of the three files above; an uncommitted change in one of those files stops it before the branch. `PR=1` also pushes and opens the pull request:

```sh
make deps-audit FIX=1 PR=1
```

## ⚖️ The licences of the dependencies

A bundle is a combined work. A copyleft package in it puts its conditions on the whole app, and a package without a licence cannot be distributed at all. `make reuse` covers the app's own files; `deps-audit` covers what the app takes from others: the same shipped packages, held against the licence `appinfo/info.xml` declares.

| Lock file | Where the licence comes from |
|---|---|
| `composer.lock` | the `license` of each package, a list of the licences it is offered under |
| `package-lock.json`, `npm-shrinkwrap.json` from lockfile version 2 | the `license` of each package entry |
| `pnpm-lock.yaml`, `yarn.lock`, a `package-lock.json` of version 1 | the package's manifest in the registry the app's `.npmrc` names, `npm view <package>@<version> license`; the packages are found by walking the lock file from the dependencies of `package.json`, so a dev dependency, which does not ship, is left out |

The findings:

- `[!]` `licence-incompatible`: a licence that cannot be combined with the app's, such as `GPL-2.0-only` in an `AGPL-3.0-or-later` app, or a GPL or AGPL package in an app under MIT or Apache-2.0. The finding says why, from the licence table
- `[!]` `licence-non-free`: a licence that forbids redistribution or commercial use, such as `CC-BY-NC-4.0` or `UNLICENSED`
- `[!]` `licence-missing`: a shipped package that states no licence
- `[i]` `licence-unknown`: a licence that is no SPDX expression, `SEE LICENSE IN LICENSE.md` for instance, or one the table gives no verdict on; it is shown as written. A licence the registry did not return is reported here as well
- `[i]` `licence-summary`: the shipped packages grouped by licence, for the release notes and the App Store listing

An expression with `OR` passes when one of its licences does, because the app can take the package under that one; one with `AND` passes when all of them do. An app may declare several `<licence>` elements, and a package then has to go with each of them. Without a licence in `info.xml`, or with one the table does not know, no compatibility is judged and the summary says so; non-free and missing licences are reported regardless.

The gate is the lint-licences workflow of [ncmake-workflows](https://github.com/ernolf/ncmake-workflows), which fails on the three `[!]` findings.

## 📋 The licence table

Which licences go together is data, not code: `lib/licences.json` of ncmake, so it can be corrected without a change to the analyser.

| Key | What it holds |
|---|---|
| `groups` | every licence the table judges, in one group each: `permissive`, `apache`, `weak-copyleft` (LGPL-2.1, MPL-2.0), `lgpl-3.0`, `gpl-2.0-only`, `gpl-2.0-or-later`, `gpl-3.0` and `agpl-3.0` |
| `compatible` | for the group of the app's licence, the groups of a dependency licence that can be combined with it in one distributed work |
| `notes` | per group of a dependency licence, why it does not go with the others; the finding quotes it |
| `non-free` | the licences that forbid redistribution or commercial use |
| `not-spdx` | the ids among them that are no SPDX id: `proprietary`, which composer writes, and `UNLICENSED`, which npm writes |
| `aliases` | ids that are deprecated or not SPDX, mapped to the id they stand for: `GPL-2.0` to `GPL-2.0-only`, `agpl` from `info.xml` to `AGPL-3.0-or-later`; `null` where the id does not say, as `BSD` |
| `examples` | a licence, the licence of an app and the verdict, `compatible`, `incompatible`, `non-free` or `unknown` |

Ids are matched regardless of case, as SPDX does, and an exception after `WITH` leaves the licence as it is, since it only adds permissions. A licence the table does not name gets no verdict: EPL-2.0, for instance, goes with the GPL only where the package names the GPL as a secondary licence, and that is not in its id.

Every example is tested before an app is judged, and an example that does not hold stops the run. `make deps-audit ARGS=--self-test` tests the examples and nothing else, and holds every id of the table against the SPDX licence list, `data/spdx-licenses.json` of ncmake: an id in `groups`, `non-free` or the targets of `aliases` has to be on it, unless `not-spdx` names it, and then it must not be. The keys of `aliases` are left out, they are the ids that are not SPDX or no longer are. The smoke workflow of ncmake runs it on every pull request, so a change to the table carries the examples that show it, and a typo in an id does not leave a licence without a verdict.

## 🐘 What php-audit checks

The developer manual of Nextcloud says how the server loads the classes of an app, what an app may call and where it registers what it has. `php-audit` reads the PHP source and says where the app does it another way. Every PHP file in `appinfo/`, `lib/` and `templates/` is parsed with [nikic/php-parser](https://github.com/nikic/PHP-Parser) in the build image of the PHP floor; nothing of the app runs.

The report starts with an inventory, `"inventory"` in the JSON:

- the classes of the app, with what each extends and implements
- what `Application::register()` registers with `IRegistrationContext`
- what `info.xml` names: background jobs, settings, commands, DAV plugins, repair steps, navigation and the like
- the background jobs, with their kind (timed, queued), interval, time sensitivity and, for a timed one, whether `info.xml` lists it
- the endpoints, which the report prints as a table: every route with verb, path, kind, controller method, access and OpenAPI scope, then the DAV plugins and the capabilities
- the PHP extensions the code uses beyond those every maintained server has, `optional` where every use is guarded, and whether `info.xml` names each as `<lib>`

Then the findings:

| Finding | What it says |
|---|---|
| `[!]` `autoloader-generic` | no `composer/autoload.php`: the server registers its generic loader and looks every class up in the file system. The finding names the `composer/composer.json` that makes `composer dump-autoload` write one with a class map |
| `[!]` `autoloader-not-optimized` | `composer/autoload.php` without `config.optimize-autoloader`, so without a class map |
| `[!]` `autoloader-authoritative` | an autoloader optimized beyond level 1, which breaks the upgrade of the app |
| `[!]` `autoloader-app-namespace` | `autoload.psr-4` does not map the namespace of the app to `lib/` |
| `[!]` `autoloader-not-shipped` | `composer/autoload.php` requires a `vendor/autoload.php` that is neither committed nor written by the build |
| `[!]` `namespace-mismatch` | a class in `lib/` whose name does not follow PSR-4 below the app namespace. A class that a Composer installation below `lib/` (a directory with `composer/autoload_real.php`) or a `classmap` or `psr-4` entry of another namespace in a `composer.json` of the app loads is left out |
| `[!]` `psr-0` | a `psr-0` autoload entry |
| `[!]` `vendor-shadows-server` | a package in `vendor/` that the server ships itself in a declared major. Without an installed `vendor/` the packages come from `composer.lock` |
| `[i]` `dev-tools-in-root` | development tools in `require-dev` of the root instead of a `vendor-bin/` per tool |
| `[!]` `php-extension-without-lib` | the code uses a PHP extension not every maintained server has, unguarded, and `info.xml` names no `<lib>` for it: the server enables the app where the extension is missing, and the app fails on its first use. One that `composer.json` requires as `ext-<name>` is left to the check of `consistency-audit`, which holds it against `<lib>` |
| `[i]` `php-extension-not-in-composer` | such an extension is missing from `require` of the root `composer.json` as `ext-<name>`. `composer install` checks it and `composer.lock` records it; the server reads only `<lib>` |
| `[i]` `php-extensions-unknown` | `data/nextcloud-server.json` could not be read, so which extensions a server has is unknown and the two findings above are left out |
| `[!]` `private-api` | `OC\` and `OC_` classes and `OC::$server`: only `OCP` and `NCU` are public |
| `[!]` `implements-consumable` | a class implements or extends what the public API marks `#[Consumable]` |
| `[!]` `ocp-missing` | a class, method or constant of the public API, or a method of it the app overrides, that a declared major no longer has. The place names the last major that has it and the replacement the deprecation names |
| `[!]` `ocp-since-above-min` | a class, method or constant of the public API the oldest declared majors do not have yet |
| `[i]` `ocp-removed-soon` | a deprecated class, method or constant of the public API that Nextcloud master no longer has. Nothing fails before the app declares a major without it, and `ocp-missing` reports it then |
| `[i]` `ocp-deprecated` | a deprecated class, method or constant of the public API, with the major that deprecates it and the replacement it names |
| `[!]` `legacy-hook` | a listener on a legacy hook of the server: `OCP\Util::connectHook()`, `OC_Hook::connect()` or `listen()` on a hook scope. `[!]` where a declared major has removed the hook or the oldest one deprecates `connectHook()`, else `[i]`. Each place names the event that replaces the hook. Which hooks were removed and by which event is data, `data/nextcloud-hooks.json`, read from the upgrade notes of the developer manual. `ocp-deprecated` leaves these calls to this finding |
| `[!]` `info-xml-class-missing`, `info-xml-class-wrong-type` | a class `info.xml` names is not in the app, or is not what the server expects in that place. A command with `#[AsCommand]` of the public API needs no Symfony `Command` in the majors that read the attribute; it is reported only when the app declares an older major, and the place names those majors |
| `[!]` `setup-check-wrong-type` | `registerSetupCheck()` is given a class that is no setup check |
| `[!]` `repair-expensive-step` | a repair step that implements `IRepairStepExpensive` outside `<post-migration>` |
| `[!]` `install-php` | `appinfo/install.php` or `appinfo/update.php` |
| `[!]` `dav-without-preload` | a DAV plugin listens to `propFind` and not to `preloadCollection` |
| `[!]` `display-name-lookup` | a user loaded with `IUserManager::get()` only for the display name |
| `[!]` `boot-listener` | `boot()` registers a listener or takes a service from the container |
| `[i]` `transaction-manual` | transactions opened and closed by hand, where `TTransactional` has `atomic()` |
| `[i]` `job-time-sensitivity` | a timed job that does not say whether it is time sensitive |
| `[i]` `time-direct` | `time()` or `new DateTime()` in `lib/` instead of `ITimeFactory` |
| `[i]` `config-without-lexicon` | app config read and written without a config lexicon |
| `[!]` `http-client-direct` | an outgoing HTTP request past `OCP\Http\Client\IClientService`: curl, Guzzle or a stream to a URL |
| `[!]` `route-target-missing` | a route names a controller class or a method that is not there, or a method that is not public |
| `[!]` `route-duplicate` | one verb and path, or one route name, declared twice, each with the line of its entry. Routes that their `requirements` tell apart are two routes |
| `[!]` `route-shadowed` | a route that no request reaches: an earlier route of the same verb takes every URL of it. The server takes the first route that matches, the route attributes before `appinfo/routes.php`, there `routes` in the order of the file, then `resources`. Each place names the routes that take its URLs. It is reported only where both routes are read in full, their order is fixed and every placeholder is a whole segment |
| `[!]` `route-unreferenced` | a route outside OCS that nothing in the app calls. A text the frontend joins to a value before it, `${base}/recipes`, counts as the end of a path; a name built as `Application::APP_ID . '.page.index'` counts, and one a helper builds as `'<id>.api.' . $name` counts with each text the PHP source passes it |
| `[i]` `cors-unreferenced` | the same for a route whose method has `CORS` or that answers OPTIONS, which is there for clients outside the app |
| `[i]` `link-unreferenced` | the same for a GET route with `NoCSRFRequired`, which a link or a bookmark opens: a share link, a feed, the redirect of an old URL |
| `[i]` `ocs-unreferenced` | the same for an OCS route, which is there for clients outside the app |
| `[!]` `frontend-url-without-route` | the frontend or a template builds a URL below `/apps/<id>/` that no route matches |
| `[!]` `template-inline-script` | a `<script>` with content and neither a source nor the nonce of the response, or an event handler attribute such as `onclick=`, in `templates/`. The Content Security Policy of the server does not run it |
| `[i]` `template-inline-style` | a `<style>` with content or a `style=` attribute in `templates/`. The default policy allows inline style; a response whose policy disallows it drops it |
| `[i]` `controller-method-unrouted` | a public method of a controller that no route reaches |
| `[!]` `csrf-off-state-changing` | `NoCSRFRequired` on a route outside OCS for POST, PUT, PATCH or DELETE |
| `[i]` `public-without-rate-limit` | `PublicPage` with neither `AnonRateLimit` nor `BruteForceProtection` |
| `[i]` `annotations-only` | access declared by a docblock annotation only, where every declared major has the attribute |
| `[!]` `openapi-drift` | an OCS route that is not in `openapi*.json`, or an operation there that no route provides |
| `[i]` `openapi-missing` | OCS routes and no `openapi.json` |
| `[i]` `routes-unreadable` | routes that are no constants in the source. The inventory lacks them, and the findings that need every route are left out |
| `[!]` `migration-name-length` | a table, column, index, foreign key or primary key name in a migration longer than the server allows, the default table prefix counted |
| `[!]` `migration-bool-notnull` | a boolean column that is NotNull |
| `[!]` `migration-notnull-empty-default` | a NotNull column added to an existing table with `''` as its default |
| `[!]` `migration-string-length` | a string column longer than 4000 |
| `[!]` `migration-name-collision` | one index or foreign key name on two tables |
| `[!]` `migration-class-name` | a migration file without the class the server loads from its name, or the reserved version `0` |
| `[i]` `migration-not-checked` | a declared major ncmake has no checks for, or a name or a type in a migration that is no constant |
| `[ok]` | nothing of the above |

**The endpoints** are read, not requested. A route of `appinfo/routes.php` (also `resources`, and what `registerRoutes()` is given) and of the attributes `#[Route]`, `#[FrontpageRoute]` and `#[ApiRoute]` is built the way the route parser of the server builds it: name, path and controller method. The access column has what that method declares: `NoAdminRequired`, `PublicPage`, `NoCSRFRequired`, `NoTwoFactorRequired`, `UserRateLimit`, `AnonRateLimit`, `BruteForceProtection`, `CORS`. A docblock annotation shows as `@<name>`.

A route counts as called when its name or its path is in the PHP source, the templates, the navigation of `info.xml` or the frontend source, `src/` or else `js/`. Where the frontend puts the path of the app and the rest of a URL together at run time, every text there that reads like a path below the app counts. The comments of the frontend source are left out: a `//` or `/* */` comment of JavaScript or TypeScript, also in a `<script>` of a `.vue` file, and an `<!-- -->` comment of a `.vue` file outside its `<script>`. A path in a comment is neither a call nor a URL the frontend builds. The test files are left out as well, a file in `__tests__/` or `__mocks__/` and one named `*.test.*` or `*.spec.*`: a test never reaches the browser. A route whose last placeholder has the requirement `.+` or `.*` takes a longer path too, as the server does: that placeholder holds the rest of the path, slashes included. This counts for the calls as for `frontend-url-without-route`.

**What the server has in which major** is not written into ncmake. It is read from the package `nextcloud/ocp` and from `composer.lock` of `nextcloud/3rdparty`, per major, into `data/nextcloud-ocp.json` and `data/nextcloud-3rdparty.json` of ncmake. A method the package declares again with `#[\Override]` counts from the major in which a parent has it. A finding that depends on a major is held against the range `info.xml` declares and names the major the data has: "which Nextcloud 30 is the last major to have". `ocp-missing`, `ocp-since-above-min` and `ocp-removed-soon` carry `"uses"` in the JSON, one entry per place with `place`, `symbol`, `majors` (the first and the last major that has it) and `missing`, the majors without it: those of the declared range, and for `ocp-removed-soon` those after the last one that has it, up to master.

**The PHP extensions** a server has are the builtins of PHP (core, date, hash, json, pcre, random, reflection, spl, standard) and those that the `composer.json` of the server and the list "Required PHP Modules" of the admin manual name for every maintained major, `extensions` and `manual_extensions` of `data/nextcloud-server.json`. Which extension a class or a function of PHP belongs to is `data/php-extensions.json`, read from [JetBrains/phpstorm-stubs](https://github.com/JetBrains/phpstorm-stubs). A class or a function that `3rdparty/` declares as a polyfill in every maintained major, `Normalizer` or `idn_to_ascii()` for example, is no use of the extension: the server has it either way. Nor is one of an extension that a package the app ships provides as `ext-<name>` in `composer.lock` or `vendor/composer/installed.json`, a polyfill such as `symfony/polyfill-iconv`: the app brings it along. A use is a `new`, a static call, a class constant, a function call, an `extends` or `implements`, and `OC\RedisFactory::getInstance()` of the server for redis.

A use is guarded where the same file asks `extension_loaded()`, `class_exists()`, `interface_exists()`, `enum_exists()`, `function_exists()` or `is_callable()` for it, or calls a method of the app that asks one of them on a receiver whose class the file states, as `IconBuilder` of theming calls `canConvert()` of its `ImageManager`, which asks `extension_loaded('imagick')`, or `isAvailable()` of `OC\RedisFactory` for redis, or where a `try` that catches `Error` or `Throwable` is around it. An extension with only guarded uses is optional: the app runs without it, as it does without Memcached, LDAP or Imagick where it offers them, and that is no finding. The inventory lists it as `optional`.

**The migrations** are checked the way `OC\DB\MigrationService` checks them when the app is installed or updated, without a server: the steps of `changeSchema()` in `lib/Migration/` run in the order the server runs them, and each step is held against the schema before it. What the server checks in which major is read from its source into `data/nextcloud-server.json`. Up to Nextcloud 32 the checks apply only where `<dependencies><database>` in `info.xml` is missing or names `oci`. A migration finding names the majors it holds for; there the server stops the install or the update.

**What it cannot tell.** A class is judged by what it extends only where all of that is a class of the app, of the public API or of PHP. An interval given as a class constant is not resolved and stays empty in the inventory. A class of another app is not counted as private API. A file that does not parse is named in the report and left out of the audit.

`http-client-direct`, `csrf-off-state-changing`, `public-without-rate-limit` and `annotations-only` carry `"security": true` in the JSON, like the vulnerability findings of `deps-audit`.

The parser is the release `data/tools.json` of ncmake names, the tarball of the commit Packagist records for it. It is fetched once into `tools/` of the ncmake cache and mounted read-only into the container. Nothing is installed into the app, and no `composer.json` or `composer.lock` changes.

The report is written to `build/reports/php-audit.txt` and `build/reports/php-audit.json`, and what the PHP half read stays in `build/php-audit`. The exit code is 0 with or without findings, and 2 when the run could not be carried out. The gates are workflows of [ncmake-workflows](https://github.com/ernolf/ncmake-workflows): lint-migrations for the `[!]` findings of the `migration-*` rules, lint-ocp for `ocp-missing` and `ocp-since-above-min`, lint-routes for `route-target-missing`, `route-duplicate`, `route-shadowed`, `frontend-url-without-route` and, where the repository opts in, `route-unreferenced`, lint-autoloader for the `[!]` findings of class loading and `vendor-shadows-server`, lint-info-xml-classes for `info-xml-class-missing`, `info-xml-class-wrong-type`, `setup-check-wrong-type` and `repair-expensive-step`, and lint-openapi for `openapi-drift`. Each such finding ends with a line that names its workflow, `ncmake's lint-ocp workflow fails on this.`, with the repository variable where the gate is opt-in.

## 🔑 What secrets-audit checks

A private key, an API token or an `.env` file committed to an app repository is public as soon as it is pushed. It stays in the history after a later commit removes it, and when it sits in the shipped file set, in a vendor package or under `keep_extra` for instance, it is in every tarball on the App Store as well. `secrets-audit` runs [gitleaks](https://github.com/gitleaks/gitleaks) in two scopes:

| Scope | What it reads |
|---|---|
| `SCOPE=shipped` | the files `make stage` takes from the checkout, copied aside as `make stage` copies them; with `TARBALL=<file>` the tarball instead; in a repository without `appinfo/info.xml`, which has no keep model, the tracked files of the checkout |
| `SCOPE=history` | every commit of the checkout, for an app below the top of its repository every commit that touches the app's directory, or the commits of `COMMITS=<range>`, a git log range such as `main..HEAD`; it may take several words, such as `"--all --not <commit>..."` for every branch and tag without the commits a previous scan read |

`SCOPE=all`, the default, checks both. Next to the rules of gitleaks, which know what a secret looks like inside a file, a file is reported by its name:

- a private key: `*.key`, `id_rsa`, `id_ed25519` and their siblings (not `*.pub`), and a `*.pem` with a private key block
- a key store: `*.p12`, `*.pfx`
- an `.env` file, but not `.env.example`, `.env.sample`, `.env.dist`, `.env.template` or `.env.defaults`, which hold no secret
- the `auth.json` of composer with a credential under one of the keys composer writes into a new `auth.json`, `data/composer-auth.json` of ncmake, and an `.npmrc` with a token

Files that are public by design are never reported, wherever the repository keeps them: the certificate of the [[Integrity signature]], `.ncmake/certificate.crt`, the signature `appinfo/signature.json`, which every server checks the app against and every release ships, and `appinfo/checksum.json`, the list of file hashes some apps carried before that signature existed. The two `.json` files are left out only where they hold what such a file holds: a signature with exactly `hashes`, `signature` and `certificate`, and a map of path to hex digest. In the history their content at each commit decides, so a file of that name with anything else in it is checked like any other. An `appinfo/signature.json` that is no valid JSON, as a merge conflict leaves it, cannot be told from a signature by its content: in it only the matches of the two rules without a format, below, are left out, and `signature-invalid` names it. The key that signs is reported wherever it appears. A private key block without a key in it, no base64 run of 64 characters, is the template of a library that writes keys, and no match at all.

Generated files are full of strings that gitleaks takes for a key: hashes, minified names, content digests and embedded data. A file counts as generated by its name, a source map (`*.map`), a minified file (`*.min.js`, `*.min.css`), a chunk of a bundle (`*.chunk.js`, `*.chunk.mjs`) the cache of a tool (`.php-cs-fixer.cache`, `.phpunit.result.cache`, `.eslintcache`) or a page of built documentation (`assets/js/<name>.<8 hex digits>.js`, as a static site generator writes it), or by its place, below a directory that `.gitignore` takes for build output, as `js/` and `vendor/` are for make. In the history the `.gitignore` of the checkout decides for every commit. These files are scanned like any other, since a key a build takes from the environment ends up exactly there. What changes is how two rules count in them: `generic-api-key`, which takes any string of high entropy next to a word such as key or token, and `sourcegraph-access-token`, which takes any 40 hex digits and so every SHA-1. Their matches there are `[i]`, not a secret, unless the line holds an `sgp_` token, which has a format of its own. A page of built documentation copies the curl lines of its source, which is scanned itself, so `curl-auth-user` and `curl-auth-header` are `[i]` there as well. Every other rule, a private key or the token of a provider, is `[!]` in a generated file as well.

Some values are no secret by their form, their key or their file, and their matches are `[i]` in `not-secrets`:

| What | For instance |
|---|---|
| the name of a constant | `KEY_CHARS` |
| a run of the alphabet, as a table of characters is written | `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` |
| a property access in code, unquoted | `options.privateKeys` |
| a hash under a key that says so | `tokenHash`, `integrity`, `source_sha256`, `fingerprint`, `keygrip` |
| the checksum of a file under the file's name | `"lib/Controller/NoteApiController.php": "<hex>"` |
| the nonce of a WebSocket handshake | `Sec-WebSocket-Key: ...` |
| the text of an HTML element after an attribute that holds the word | `<span class="token plain">...` of a code highlighter |
| a test key of Stripe | `sk_test_...` |
| a match in a translation | `l10n/*.js`, `l10n/*.json` |

Test data, the report of a test run and example code carry keys and tokens made up for them, and their matches are `[i]` in `samples`: below `test/`, `tests/`, `fixtures/`, `__fixtures__/`, `testdata/` or a source set `src/<name>Test/`, a `*.test.*`, `*.spec.*`, `*.golden.*`, `*.mock.*`, `*Test.php` or `*_test.go`, below `newman/` or a Postman collection, and below `example/`, `examples/`, `example-<name>/` or the `demo/` of a vendor package. A private key and a GitHub token stay `[!]` there: a real one ends up in a test as easily as anywhere else. A token a test run used against a real server stays valid until it is revoked.

`make secrets-audit ARGS=--self-test` checks that each rule id the analyser names is a rule of gitleaks, `data/gitleaks-rules.json` of ncmake, and that each of these tables judges its examples and counter-examples as it should, and nothing else; the smoke workflow of ncmake runs it on every pull request, so a rule gitleaks renames or drops does not turn those matches into secrets unnoticed.

Docs, examples and test scripts are full of credentials that only stand for one: `admin:admin`, `"$USER:$PASS"`, `app-password` or `<password>` in a curl line. A match whose value is such a placeholder is `[i]`, not a secret. What counts as one is a list of its own, described under [Placeholders](#-placeholders). Only the value gitleaks matched decides, never the rest of the line, so `admin:Zq8vR2kLmP4x` in the same README stays `[!]`.

The findings:

- `[!]` `secret-shipped`: a secret in what ships. Take it out of the release and revoke it
- `[!]` `secret-in-history`: a secret in a commit, with the commit that added it. It has to be revoked: removing it from the repository does not make it secret again, every clone has the commit
- `[i]` `public-files`: the matches of gitleaks left out in each public file, with the scope and the number of commits, so it shows that the file was read
- `[i]` `signature-invalid`: each `appinfo/signature.json` that is no valid JSON, with the scope and the number of commits
- `[i]` `generated-files`: the matches without a format of their own in each generated file, with the scope, the number of commits and the rules; the ten files with the most matches, all of them with `ARGS=--details`
- `[i]` `not-secrets`: the matches that are no secret by their form, their key or their file, in each file, with what the file holds, the scope, the number of commits and the rules; the ten files with the most matches, all of them with `ARGS=--details`
- `[i]` `placeholders`: the matches whose value is a placeholder in each file, with the scope, the number of commits and the rules; the ten files with the most matches, all of them with `ARGS=--details`
- `[i]` `samples`: the matches in test data, the report of a test run or example code, in each file, with what the file is, the scope, the number of commits and the rules; the ten files with the most matches, all of them with `ARGS=--details`
- `[i]` `composer-auth-unchecked`: `data/composer-auth.json` could not be fetched, so no `auth.json` is checked for a credential
- `[ok]` no secret in a scope, with the number of files or commits it read

Each finding gives the rule, the file, the line and the commit, and never the secret: gitleaks runs with `--redact`, and a file found by its name is named, not shown. To find it, `ARGS=--reveal` adds the line of each finding to the report on the terminal, or for a file found by its name the lines that carry the credential; a key file is the secret as a whole and is not printed. What `--reveal` shows never reaches the JSON, and a run where `CI` is set refuses it, since a CI log is read by others. Both findings carry `"security": true` in the JSON, and a fingerprint, `<commit>:<file>:<rule>:<line>` in the history and `<file>:<rule>:<line>` in what ships. That fingerprint in the repository's `.gitleaksignore` silences a finding that is revoked and meant to stay, or that is no secret at all, a file found by its name included; the repository's `.gitleaks.toml` configures gitleaks for both scopes. `"rules"` in the JSON is a sha256 over everything besides the commits that decides the result: the gitleaks version, the analyser, the keys of `auth.json` it checks, the placeholders and the repository's `.gitleaks.toml` and `.gitleaksignore`. A tool that keeps the result of a history scan and later scans only `COMMITS="--all --not <tips>"` scans in full again once that value changes. The lists of the JSON come in the order of the report, so two runs of the same tree give the same JSON.

**False positives.** gitleaks takes some values for secrets that are none: the test secret of RFC 4226 and RFC 6238 in a unit test, for instance, which its rule `generic-api-key` reports. `make secrets-ignore` runs `secrets-audit` with the same `SCOPE=`, `TARBALL=`, `COMMITS=` and `ARGS=`, lists its findings numbered, asks which are false positives, by number, range (`1 3-5`) or `all`, and why, and appends the fingerprint of each to `.gitleaksignore`, under a comment that documents it:

```text
# generic-api-key in tests/unit/OtpServiceTest.php:34, 072899102f2e (2026-06-26): RFC 6238 test secret
072899102f2e6f1c...:tests/unit/OtpServiceTest.php:generic-api-key:34
```

`REASON=<text>` gives the reason up front. A finding already in the file is not listed again, and without a terminal the target only lists. It writes the file and stops; `COMMIT=1` commits it on the branch `ncmake/secrets/ignore`, `PR=1` also pushes and opens the pull request. `.gitleaksignore` is outside the keep model and never ships. In an app set up for REUSE (`LICENSES/`, `REUSE.toml` or `.reuse/dep5`), a new `.gitleaksignore` starts with the copyright and licence `REUSE.toml` states for itself, as `.gitignore` and the other ignore files carry them, so `make reuse` stays green; an existing one without a licence header is named.

**`make tag` and `make dist` run it.** `make tag` checks what ships before its confirmation, `make dist` the staged tree before it packs it, both through the core's `ship_check`, and both stop on `secret-shipped`. `NO_SECRETS_AUDIT=1` goes on regardless. The history is not checked there: an old leak that is revoked must not block every release. Its gate is the lint-secrets workflow of [ncmake-workflows](https://github.com/ernolf/ncmake-workflows), which checks the commits of a push or a pull request.

gitleaks is the Linux binary of its GitHub release, the one `data/tools.json` of ncmake names and checked against the digest GitHub publishes for it, kept in `tools/` of the ncmake cache and run in the throwaway Node container, which carries git; the fetcher is the one of the [[Lint]] module, which `make dev-init` brings along. It reads no network. It exits 1 on a `[!]` finding.

### 🧩 Placeholders

The placeholders are data, not code: `lib/secrets-placeholders.json` in the ncmake repository, fetched and refreshed with the analyser. Each entry is one regular expression of JavaScript with a note and its examples:

```json
{
  "note": "a value that asks for one's own",
  "match": "^your[-_][\\w.-]+$",
  "examples": ["YOUR_PASSWORD", "your-token-here", "your_api_key"]
}
```

`match` is tested without regard to case against the whole value gitleaks matched, without its quotes, and for a `user:password` pair against the password as well, so `admin:<password>` is a placeholder by the entry for angle brackets. The list holds the user name repeated as the password, the words that stand for one (`changeme`, `secret`, `password`, `xxx`), values that ask for one's own (`YOUR_PASSWORD`), shell variables (`$PASS`, `${NC_PASS}`), an expression of the shell or of GitHub Actions the value is taken from (`${NC_PASS:-admin}`, `$(cat token)`, `${{ secrets.TOKEN }}`), placeholders in angle brackets or braces (`<password>`, `{{ password }}`), words that name what stands in their place (`app-password`, `ADMIN_PASSWORD`) and a value cut short (`sk-abc...`).

A placeholder that is still reported goes into that file as a new entry, in a pull request to ncmake. Every example has to match its entry, or the run stops with exit code 2, so an entry cannot quietly match nothing. Write the expression as narrow as the placeholder: anchored with `^` and `$`, so a real password that only starts with a word of the list stays `[!]`. `ARGS=--placeholders=<file>` reads another file of the same form, to try an entry before it goes in. The file is part of `"rules"`, so a changed list scans the history in full again.

## 🎛️ Options

`ARGS` is passed to the analyser; a bare word in it is the checkout to read (default: the current directory). For `consistency-audit`:

| `ARGS` | What it does |
|---|---|
| *(none)* | this app |
| `‑‑details` | adds the tables behind the findings |
| `"‑‑details ‑‑top=0"` | and no row limit in those tables |
| `‑‑json` | the whole result, findings included, and nothing else |
| `‑‑no-network` | leaves the links of `info.xml` unchecked, as `NO_NETWORK=1` does |
| `‑‑help` | the analyser's own option list |

`make consistency-audit NO_NETWORK=1` leaves the links of `info.xml` unchecked.

For `build-verify`:

| `ARGS` | What it does |
|---|---|
| *(none)* | this app, where its bundler config writes, else `js/` and `css/` |
| `‑‑build=dist` | another output directory |
| `‑‑details` | adds the per-file tables, with the byte counts of both builds |
| `‑‑once` | one build instead of two |
| `‑‑fresh` | the output was built by `make build` right before, on this working tree |
| `‑‑keep` | keeps the scratch tree and the log each build step writes |
| `‑‑json` | the whole result, findings included, and nothing else |
| `‑‑help` | the analyser's own option list |

For `changelog-lint`:

| `ARGS` | What it does |
|---|---|
| *(none)* | this app, this version |
| `‑‑nightly` | the section a nightly is read from |
| `‑‑json` | the whole result, findings included, and nothing else |
| `‑‑help` | the analyser's own option list |

For `php-compat`:

| | What it does |
|---|---|
| *(none)* | the floor and the ceiling |
| `PHP=all` | every minor in between too |
| `NEXT=1` | and the newest PHP ahead of master |
| `ARGS=‑‑details` | every file behind the findings |
| `ARGS=‑‑json` | the whole result, findings included, and nothing else |
| `ARGS=‑‑help` | the analyser's own option list |

For `deps-audit`:

| `ARGS` | What it does |
|---|---|
| *(none)* | `composer.lock` and the npm lock file |
| `‑‑details` | every advisory and package of a finding, not the first three, and every licence of the summary |
| `‑‑json` | the whole result, findings included, and nothing else |
| `‑‑no-advisories` | abandoned packages and licences only, no vulnerability; `NO_ADVISORIES=1` says the same |
| `‑‑self-test` | the licence table against its examples and its ids against the SPDX licence list, and nothing else |
| `‑‑help` | the analyser's own option list |

For `php-audit`:

| `ARGS` | What it does |
|---|---|
| *(none)* | the inventory and the findings |
| `‑‑details` | every place of a finding, not the first three |
| `‑‑json` | the whole result, inventory and findings, and nothing else |
| `‑‑help` | the analyser's own option list |

For `secrets-audit`:

| | What it does |
|---|---|
| *(none)* | what ships and every commit |
| `SCOPE=shipped` | what ships, as `make tag` checks it |
| `SCOPE=history` | every commit |
| `TARBALL=<file>` | a tarball as what ships, the one `make dist` packs for instance |
| `COMMITS=<range>` | the commits of a git log range, such as `main..HEAD` or `"--all --not <commit>"`, instead of every commit |
| `ARGS=‑‑details` | every commit that changed a file found by its name, and every file whose matches are set aside |
| `ARGS=‑‑placeholders=<file>` | the placeholders of that file instead of the list of ncmake |
| `ARGS=‑‑reveal` | the line of each finding, on the terminal only; refused where `CI` is set |
| `ARGS=‑‑json` | the whole result, findings included, and nothing else |
| `ARGS=‑‑self-test` | the gitleaks rules the analyser names against those of gitleaks, and nothing else |
| `ARGS=‑‑help` | the analyser's own option list |

For `install-test`:

| | What it does |
|---|---|
| *(none)* | the lowest and the highest major an image exists for |
| `NC=all` | every major in between too |
| `NC="34 master"` | the servers it names |
| `TARBALL=<file\|URL>` | that release tarball instead of the stage, no build needed |
| `PHPUNIT=1` | the PHPUnit suite of the app on each server too |
| `COVERAGE=1` | the suite with pcov, and its coverage report |
| `ARGS=‑‑details` | every log entry behind the findings |
| `ARGS=‑‑json` | the whole result, findings included, and nothing else |
| `ARGS=‑‑help` | the analyser's own option list |

`runtime-audit` takes the same `NC=`, `ARGS=--details`, `ARGS=--json` and `ARGS=--help`. `profile` takes them too, with the highest declared major as the default, and `PREVIOUS=<tarball|URL>|none`.

```sh
make consistency-audit
make build-verify ARGS="--details"
make changelog-lint
make build-verify ARGS=--json > verify.json
make build && make build-verify ARGS=--fresh
make consistency-audit JSON=audit.json
make build && make php-compat PHP=all
make build && make php-compat NEXT=1
make build && make install-test NC=all
make install-test TARBALL=https://example.org/app-1.0.0.tar.gz
make build && make install-test COVERAGE=1
make build && make runtime-audit NC=master
make build && make profile PREVIOUS=none
make deps-audit ARGS="--details"
make php-audit ARGS="--details"
make secrets-audit SCOPE=history COMMITS=main..HEAD
```

Each of the ten targets takes `JSON=<file>`, which writes the JSON of `ARGS=--json` to `<file>` as well, from the same run, and the report is printed as without it. The file can lie outside the app; it is replaced once the run is complete, and a run that stops on an error writes none.

`--keep` and the build logs only survive with `RUNTIME=bare` and Node on the host: in a container the scratch tree lives in the container's own `/tmp` and goes with it.

Only the app itself is mounted into the container, so auditing a checkout outside it needs `RUNTIME=bare` too. An app below the top of its repository, as `apps/<id>` of a monorepo, is mounted with that top, which holds the `.git` the analysers read, and the container starts in the app's directory.

## 📦 Where the analysers live

`make dev-init` fetches `mk/audit.mk` along with the other **developer modules**, so someone who only clones your app to build it never sees these targets.

The analysers are dependency-free ESM files and share the report core with the [[Bundle analysis]], so findings read the same way everywhere. They live in the per-machine ncmake cache, are fetched on first use and refreshed on the same TTL and ETag terms as the modules, and are mounted read-only at `/ncmake` into the throwaway Node container. The fetch happens only when one of the targets is on the command line, so no other target in any app pays for it. `php-compat` runs its PHP versions in the build images of ncmake and hands only their output to the analyser, and `deps-audit` runs its composer half, `lib/deps-audit.php`, in the build image of the PHP floor in the same way. `php-audit` runs its parser half, `lib/php-audit.php`, there as well, with nikic/php-parser mounted read-only beside it. `secrets-audit` gets the gitleaks binary mounted beside it, as `lint-actions-security` gets zizmor.

## ❓ FAQ

**Why does `build-verify` flag a file in `js/` when `js/` is git-ignored?** Because `make dist` packs the working tree: a stale build in it ships. The finding is about the bytes a release would carry, not about what git tracks.

**What do I do with a differing file?** `make dist-clean && make build`, then commit what the build wrote. Run `build-verify` again and the file is identical.

**A file is named as not reproducible. Is that my bug?** Not necessarily: a build that writes a timestamp or an unstable order into its output differs from itself. The verifier names such a file and passes no verdict on it, because nothing can be concluded from a build that does not reproduce.

**Can CI run them?** `consistency-audit` and `changelog-lint` cost a second, and all `consistency-audit` reads from the network is one `HEAD` per link of `info.xml`, besides the generated data of ncmake, which is cached like the analyser, so they are cheap anywhere. `NO_NETWORK=1` leaves the links out where a runner should not reach them. `build-verify` installs and builds twice, so it belongs in a job that is allowed to take minutes. `consistency-audit` and `build-verify` are reporting targets, not gates: use `ARGS=--json` for a machine-readable result, or `JSON=<file>` to get it beside the report from the same run. After a `make build` in the same job, `ARGS=--fresh` tells `build-verify` so, and where that output matches its first build, the second build does not run. `changelog-lint` exits 1 on a `[!]` finding, so its job fails where the App Store would publish the release without its changelog; made a required check, that failure holds the merge back. `php-compat` needs the network for the images, and runs one image per PHP version; it exits 1 on a `[!]` finding as well, so it fits a job after `make build`. `deps-audit` exits 0 with findings; the jobs that gate on it, for advisories and for licences, read `build/reports/deps-audit.json`. Where the job log is public, `NO_ADVISORIES=1` keeps the vulnerabilities out of it. `php-audit` exits 0 with findings as well and writes `build/reports/php-audit.json`; it needs the network once per machine, for the parser. `secrets-audit` reads no network and takes seconds; `SCOPE=history COMMITS=<base>..<head>` checks what a pull request adds.
