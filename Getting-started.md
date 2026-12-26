# Getting started

Adding ncmake to an app is a single committed file. This page covers the two ways to install it, how the shared Makefile keeps itself current, what to put in your app's own README, and the badge.

## 🧩 The bootstrap stub (recommended)

Put the bootstrap stub into the root of your app repository as `GNUmakefile`, once:

```sh
curl -fLO https://raw.githubusercontent.com/ernolf/ncmake/main/bootstrap/GNUmakefile
git add GNUmakefile
```

**In an app set up for REUSE** (`LICENSES/`, `REUSE.toml` or `.reuse/dep5`), the stub brings its own license: it is under MIT, so `LICENSES/` needs `MIT.txt`. `make reuse FIX=1` downloads it when it is missing, and it is committed with the stub:

```sh
make reuse FIX=1
git add LICENSES
```

The stub is a dozen lines that never need a change. It fetches the real Makefile into a per-machine cache and includes it from there. Every developer who clones your app and runs `make` automatically gets the current ncmake, on every machine, for every app, from one shared cache.

**Why `GNUmakefile`.** GNU make reads the first of `GNUmakefile`, `makefile` and `Makefile` it finds and none of the others. As `GNUmakefile` the stub is the file make reads, whatever other build file your app keeps; that file still runs with `make -f <name>`. An app that committed the stub as `Makefile` keeps working as long as no `makefile` or `GNUmakefile` sits beside it. `git mv Makefile GNUmakefile` removes that condition, and `make consistency-audit` points it out.

The stub is the only thing you install by hand. Everything else ncmake contributes to your repository — the CI workflows (see [[Workflows]]) — is installed and updated through `make` targets once the stub is in place.

> [!IMPORTANT]
> **Only the stub lands in your repository**, and in an app set up for REUSE the text of its license. Nothing you run changes the stub file you committed; only the [[workflow updater|Workflow updater]], where you installed it, proposes a newer one in a pull request. The fetched Makefile lives in `~/.cache/ncmake/`, outside of every project. Running `make` creates or modifies nothing in your checkout (apart from the usual build outputs such as `build/`, `js/` and `vendor/`, which belong in your `.gitignore` anyway, as in every Nextcloud app). `git status` stays clean; there is nothing extra to ignore.

**How the cache stays current.** At most once per day (`NCMAKE_TTL_MIN`, default 1440 minutes) the cached Makefile checks upstream with a conditional GET (ETag): unchanged or offline keeps the cache, a new version replaces it and is used from the next run on. `make self-update` forces a refresh at any time.

**Pinning a version.** By default the stub follows the `main` branch. To pin your app to a fixed ncmake version, set `NCMAKE_REF` in the stub to a tag:

```make
NCMAKE_REF ?= v1.0.0
```

## 📄 The full copy (self-contained alternative)

If you prefer a repository without any fetch-at-build-time behavior, commit the full Makefile instead, as `GNUmakefile` for the same reason as the stub:

```sh
curl -fLo GNUmakefile https://raw.githubusercontent.com/ernolf/ncmake/main/core/Makefile
```

A committed copy never modifies itself. `make self-update` downloads the newest version over it; review the diff and commit it like any other change.

## 🔍 What happens when you run make

```mermaid
flowchart TD
    A["make &lt;target&gt;"] --> B{Stub or full copy?}
    B -- stub --> C{"~/.cache/ncmake/<br>Makefile present?"}
    C -- no --> D[fetch once from GitHub]
    C -- yes --> E{"older than<br>NCMAKE_TTL_MIN?"}
    E -- yes --> F["conditional GET (ETag):<br>new version → refresh cache<br>unchanged/offline → keep cache"]
    E -- no --> G
    D --> G[include cached Makefile]
    F --> G
    B -- full copy --> H[use the committed Makefile as is]
    G --> I[run the target]
    H --> I
```

The first `make` after a fresh `git clone` needs network once (to fill the cache); after that everything works offline.

**When the network fails.** Every download and every call to GitHub on the host runs through one script, `lib/retry.sh` of the ncmake repository, cached as `retry.sh-<ref>` next to the Makefile. It tries a call up to `RETRY_MAX` times (default 30), 1, 2 and 5 seconds apart and then `RETRY_PAUSE` seconds (default 10), and names every failed try: most disruptions are over within the first two retries. A lost or refused connection, a timeout and HTTP 408, 429 and 5xx are tried again; a final answer such as HTTP 404 ends the call at once. A fetch ncmake can do without, such as the refresh of a cached copy, gives up at once when the host is offline. The first fetch of the Makefile by the stub comes before the script and uses curl's own retry, whatever failed: up to `RETRY_MAX` tries within `RETRY_MAX_TIME` seconds (default 600), the pause doubling from one second; the stub reads both from the environment or the command line only. The first fetch of the script itself uses curl's own retry on the same two limits, but gives up at once when the host is offline. git and gh do not tell a lost connection from a final answer, so every failure of theirs is tried again. Before a pull request or a gist is created again, ncmake checks whether the last try went through; the App Store calls that register the app and publish or delete a release run once. A composer or npm step of `make build` that fails on a lost connection while it fetches (`curl error 7`, `35`, `52` or `56` of composer, `ECONNRESET`) runs again on the same terms; any other failure of the step ends the build at once.

**`api.github.com` on a GitHub-hosted runner.** Some of these runners resolve `api.github.com` to `127.0.0.2`, where a proxy listens on the host. In a rootless container that address is the container itself, so composer gets `curl error 7` on every try ([actions/runner-images#15583](https://github.com/actions/runner-images/issues/15583)). Where the host resolves the name to a loopback address, ncmake says so and gives its podman and rootless docker containers the first name server of the host that is no loopback address, with `--dns`. It changes nothing on the host, and on any other host the containers start without the option.

## 📝 The Installation section for your app's README

Every ncmake app's install instructions should read the same and stay short: one line for the App Store, one that points at the shared install guide. Do not repeat tarball or `make` steps in the app README — they live in the guide, in one place, so a change is made once.

If the app is in the App Store:

```markdown
## Installation

The app is published in the [App Store](https://apps.nextcloud.com/apps/<app>). Install it through [Nextcloud's app management UI](https://docs.nextcloud.com/server/latest/admin_manual/apps_management.html#managing-apps) (**Apps** → search for **<App name>** → Install) or with `occ app:enable <app>`.

It is built with [ncmake](https://github.com/ernolf/ncmake). To build and install it from source — release tarball, `make rsync` or `make cp` — see the [installation guide](https://github.com/ernolf/ncmake/wiki/Installation).
```

If it is not (yet) in the App Store, drop the first paragraph:

```markdown
## Installation

This app is not yet in the App Store. It is built with [ncmake](https://github.com/ernolf/ncmake). To build and install it from source — release tarball, `make rsync` or `make cp` — see the [installation guide](https://github.com/ernolf/ncmake/wiki/Installation).
```

Replace `<app>` with the app id and `<App name>` with the app's display name (the exact term users search for in the App Store). Anything genuinely app-specific — a migration note, a link to the app's own developer docs — follows as its own subsection.

## 🏅 Show that your app uses ncmake

If ncmake is useful to you, add the badge to your app's README:

[![built with ncmake](https://cdn.jsdelivr.net/gh/ernolf/ncmake@main/img/ncmake-badge.svg)](https://github.com/ernolf/ncmake)

```markdown
[![built with ncmake](https://cdn.jsdelivr.net/gh/ernolf/ncmake@main/img/ncmake-badge.svg)](https://github.com/ernolf/ncmake)
```

The badge is a small SVG served from this repository through the jsDelivr CDN and links here; it is purely cosmetic and reports nothing back. To actually find the apps that use ncmake, search GitHub's code search for the fetch URL every stub carries — that signal does not depend on the badge:

<https://github.com/search?q=%22raw.githubusercontent.com%2Fernolf%2Fncmake%22&type=code>

The same from the command line needs a recent `gh` (2.10 or newer, for the `search` command):

```sh
gh search code 'raw.githubusercontent.com/ernolf/ncmake' --json repository --jq '.[].repository.nameWithOwner' | sort -u
```

> [!NOTE]
> Both queries hit code-search indexes that only contain public repositories GitHub has already picked up, so a freshly created consumer can take weeks to appear. The bootstrap stub is committed regardless, so a consumer becomes findable the moment its repo is indexed.

## Next steps

- **[[How ncmake understands your app]]** — what ncmake reads from your app's own files
- **[[Building and packaging]]** — `make build`, the keep model, deploying to a test instance
- **[[Step by step]]** — the whole life of an app with ncmake, in order
