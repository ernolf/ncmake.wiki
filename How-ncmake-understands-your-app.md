# How ncmake understands your app

Nothing is configured twice, everything is read from files your app has anyway.

## 🧠 What is read, and from where

| Fact | Source |
|---|---|
| App id | `<id>` in `appinfo/info.xml` |
| Version | `<version>` in `appinfo/info.xml` |
| PHP build needed? | `composer.json` declares runtime requirements (anything besides `php`, `ext-*` and `bamarni/composer-bin-plugin`), or the app has `composer/autoload.php` next to a `composer.json` |
| Frontend build needed? | `package.json` has a `build` script |
| Is `js/` (or `vendor/`) a build artifact? | `.gitignore` (evaluated via `git check-ignore`) |
| PHP container images | build image from the min-version in `appinfo/info.xml`, never below the PHP floor of the newest end-of-life Nextcloud major; analysis on the current composer image |
| Node container image | `engines.node` in `package.json`: the newest Node LTS line it allows that is not end of life |
| Frontend package manager | the lock file: `package-lock.json` npm, `pnpm-lock.yaml` pnpm, `yarn.lock` yarn; none means `npm install` |

The `.gitignore` line deserves a word: when `js/` is gitignored, it is a build output and must exist before packaging (`make dist` refuses otherwise and tells you to run `make build`). When `js/` is committed, as in apps that ship their built frontend in git, a fresh checkout is already complete and packages without building. The same logic applies to `vendor/`.

The tarball and the deployed directory are always named after the **app id**, regardless of what your checkout directory is called.

## 🐳 The container runtime

`composer` and `npm` never run on your host by default. Each invocation starts a throwaway container (`--rm`), does its work in your bind-mounted checkout and disappears. Your host needs no PHP, no Node, no version juggling, and you can build against exactly the PHP the app declares as its minimum.

The runtime is auto-detected (podman preferred, then docker) and can be chosen per call, for example `make build RUNTIME=docker`:

| `RUNTIME=` | What it is | Notes |
|---|---|---|
| `podman` | rootless podman (default when podman exists) | daemonless, no idle cost, files owned by you |
| `docker` | standard rootful docker | ncmake maps your uid/gid into the container, so no root-owned files appear |
| `docker-rootless` | rootless docker | |
| `bare` | no container | composer and npm must be on the PATH |

Two PHP images are picked per task, both maintained upstream so ncmake ships no image of its own. The **build** runs in the official PHP image for your declared min-version (`docker.io/library/php:<min>-cli-alpine`, with `<min>` as major and minor, so a declared `8` picks `8.0`), which carries the newest patch release of that minor, but never below the PHP floor of the newest end-of-life Nextcloud major, the first row under *EOL Versions* in the [Maintenance and Release Schedule](https://github.com/nextcloud/server/wiki/Maintenance-and-Release-Schedule) (Nextcloud 32 and PHP 8.1 in 2026-10). An app in the App Store supports current servers, none of which runs on an older PHP; the build says so when it raises the floor. Resolving dependencies against the support floor is what packaging needs. The image carries PHP but no composer, git or unzip, so every run on it first installs git and unzip from the Alpine packages and the newest Composer 2, checked against its published SHA-256; a tool the image already has is not installed again. `apk` needs root, so this container starts as root, and with `RUNTIME=docker`, which otherwise runs as your uid and gid, the command is handed to that user through `su-exec` once the tools are in place. Composer ignores the extensions that image loads but neither `composer.json` nor a locked package requires, and also the required ones it lacks (the PHP image ships neither `bcmath` nor `soap`): installing the dependencies loads no extension, the server that runs the app does. The build names the required extensions it ignored. Everything **interactive** (`make composer`, `make psalm`) runs in the official `composer` image (`docker.io/library/composer:2`), which always ships the newest PHP patch alongside composer, git and unzip; psalm needs a current runtime, while the analysed PHP level stays pinned through `psalm.xml`, so the image's fixed PHP version does not affect the result. Node runs in `docker.io/library/node:<major>` from your `engines.node`. An app that needs a specific PHP version, or an extra extension (`ext-gd`, `ext-intl`, …) for `make composer` or `make psalm`, points `php_image`/`analysis_image` at another image in `ncmake.mk`. All images can be overridden (see [[Per-app tuning]]).

ncmake keeps these images current on its own. Before a container starts, ncmake pulls its image again once the last check is older than `IMAGE_CHECK_MIN` minutes (default `1440`, once a day), so a run in between costs no network round trip. When that pull brings a new image, the superseded one is removed right away; it stays only while a container still uses it or another tag names it. Every container ncmake starts carries the label `ncmake`. Which images ncmake uses, whether it pulled them itself or found them on the host, and when it last used and checked each one is recorded in `images.txt`. That record is state, not cache, so deleting the cache leaves it alone, and it lives beside the image store it describes. ncmake asks the CLI whether its store is rootless: a rootless store (podman run by a user, rootless docker) has its record in `${XDG_STATE_HOME:-~/.local/state}/ncmake/`, a store for the whole host (podman run by root, rootful docker) in `/var/lib/ncmake/`. Root creates that directory itself. A member of the docker group is asked once, the first time ncmake records an image with a terminal and outside CI, whether to create it with `sudo install -d -m 2775 -g docker /var/lib/ncmake`, so that every member of the group shares one record. On no, or without a terminal, the record stays in the user's own file and ncmake shows the command; `make image-setup` asks again, and once the directory is writable the user's entries move there. None of this ever stops a run: a failed check leaves the image as it is, and every message goes to stderr. `make image-clean` lists the images on the host and removes the ones you pick, see [[Target reference]].

An image reference names the image, not the registry that has to serve it. Which registries ncmake tries, and in which order, is data: [`core/image-sources`](https://github.com/ernolf/ncmake/blob/main/core/image-sources) in the ncmake repo lists, per prefix of the image reference, the sources to try, and the longest matching prefix applies. The Docker Official Images (`php`, `composer`, `node`) come from ECR Public first, then `mirror.gcr.io`, then Docker Hub, which allows the fewest anonymous pulls (100 per IPv4 address or IPv6 /64); `fsfe/reuse` comes from `mirror.gcr.io`, then Docker Hub. When a pull fails, through a rate limit, a missing image or an unreachable registry, the next source is tried, on the first pull and on the daily check alike; when every source fails, ncmake names each one with the last line its pull wrote. An image pulled from a mirror is tagged with its reference afterwards and the mirror's name removed, so the host, `images.txt` and `make image-clean` know it under one name. An image no line matches, such as one on ghcr.io that `ncmake.mk` names, is pulled from its reference. The list is fetched into the per-machine cache the first time a pull needs it and refreshed on the same terms as the Makefile, so a new mirror reaches every machine without an ncmake release. `IMAGE_SOURCES=<file>` uses a list of your own instead, which ncmake never fetches or changes.

The images ncmake pulled itself do not stay behind either. Every container run starts a detached waiter that sleeps `IMAGE_IDLE_MIN` minutes (default `10`). When no later ncmake run has started by then and no container labelled `ncmake` is running, it removes those images as `make image-clean OWN=1` does; a later run hands the job to its own waiter, so a sequence such as `make build`, `make psalm`, `make reuse` pulls each image once. Images that were on the host before, and images a container uses, stay. `KEEP=1` starts no waiter, for a series of runs that should keep the images, and neither does CI (`CI` set) or `RUNTIME=bare`.

> [!CAUTION]
> On SELinux hosts (Fedora, RHEL) bind mounts may need a `:z` label. If you hit permission errors there, run with `RUNTIME=bare` or adjust your container policy.
