# Per-app tuning

Most apps need none of this — the defaults are derived from the app itself. When an app does need to deviate, everything is set in one place.

## 🔧 Per-app overrides

**`.nextcloudignore`** removes files from within the shipped set (rsync exclude syntax, one pattern per line), for example test ballast inside shipped vendor packages:

```text
/vendor/*/*/tests/
```

**`ncmake.mk`** in the app root overrides single variables in plain make syntax. It is included first, so anything set there wins:

```make
keep_extra     = resources               # extra runtime paths to ship
php_build_cmd  = composer install --no-dev && php bin/generate.php
node_build_cmd =                         # empty = skip the npm build
php_image      = docker.io/library/php:8.2-cli-alpine   # build image, used as it is
analysis_image = ghcr.io/ernolf/ncmake-php:8.4   # composer/psalm on another PHP
```

## 📋 Variables

Set on the command line (`make build RUNTIME=bare`), in the environment, or persistently in `ncmake.mk`.

| Variable | Default | Purpose |
|---|---|---|
| `RUNTIME` | auto (`podman`, else `docker`) | container runtime: `podman`, `docker`, `docker-rootless`, `bare` |
| `TARGET` | (required by `make rsync`/`make cp`) | apps parent directory: local, `user@host:` (rsync) or `<container>:` (cp) |
| `OCC` | (unset) | `OCC=1` wraps a deploy into occ app:disable → chown → occ app:enable |
| `web_user` | `www-data` | web server user of the target instance (file owner, runs occ) |
| `ENGINE` | auto (`docker`, else `podman`) | container CLI for `make cp` (independent of `RUNTIME`) |
| `cert_dir` | `~/.nextcloud/certificates` | location of certificate, key and API token |
| `integrity_certificate` | `.ncmake/certificate.crt` | the committed public certificate that marks the app as signed, see [[Integrity signature]] |
| `php_image` | `ghcr.io/ernolf/ncmake-php:<min>` | build image (min-version, at least the floor of the newest end-of-life Nextcloud), published by [ncmake-images](https://github.com/ernolf/ncmake-images); built locally as `localhost/ncmake-php:<min>` from `php_base_image` when it cannot be pulled or `php_extensions` adds an extension it lacks; set to another image, it is used as it is |
| `php_base_image` | `docker.io/library/php:<min>-cli-alpine` | the image a local `php_image` is built from; a newer pull of it builds that image again |
| `php_extensions` | the extensions a Nextcloud server offers | the extensions compiled into `php_image` (see [[How ncmake understands your app]]); one the base image loads already is skipped; one the published image lacks makes ncmake build `php_image` locally |
| `analysis_image` | `ghcr.io/ernolf/ncmake-php:<ceiling>` | image for `composer` and `psalm` (the PHP ceiling of Nextcloud master, fully tooled) |
| `composer_image` | `docker.io/library/composer:2` | where a `php_image` built on the host takes Composer from |
| `PHP` | `max` | `max` → `analysis_image`, `min` → `php_image` (build floor); `make build` forces `min` |
| `node_image` | `ghcr.io/ernolf/ncmake-node:latest`, with the Node line `engines.node` picks mounted at `/usr/local` | the image npm runs in; set to another image, it runs as it is, on its own Node |
| `lib_node_image` | `ghcr.io/ernolf/ncmake-node:latest`, with the newest LTS line mounted at `/usr/local` | the image the analysers run in (`consistency-audit`, `changelog-lint`, `php-compat`, `bundle-report`, `build-audit`, `build-verify`, `deps-audit`); the build steps of `build-verify` and the audit of `deps-audit` run on the Node line of `node_image`, or on the Node copied out of a `node_image` of your own |
| `install_image` | `ghcr.io/ernolf/ncmake-server` | the server image of `install-test`, `runtime-audit` and `profile`, without the tag: the major or `master` is appended |
| `install_pg_image` | `ghcr.io/nextcloud-releases/aio-postgresql:latest` | the PostgreSQL `install-test` and `runtime-audit` run beside the server for an app whose `<database>` names pgsql and not sqlite |
| `runtime_params` | (unset) | values for route parameters for `runtime-audit` and `profile`, `<name>=<value> ...`; a route with a parameter neither its defaults nor this fill is not requested |
| `profile_rounds` | `5` | rounds `profile` counts per phase, after two to warm up |
| `profile_requests` | (unset) | requests `profile` sends as the admin besides the GET routes of the app, `<VERB> <path> ...` |
| `profile_redis_image` | `ghcr.io/nextcloud-releases/aio-redis:latest` | the Redis `profile` runs beside the server, and `install-test` and `runtime-audit` where the app needs Redis |
| `IMAGE_CHECK_MIN` | `1440` | minutes between upstream checks of a container image; a superseded image is removed right away |
| `IMAGE_SOURCES` | (unset) | a file of your own that lists the registries to pull each image from, used instead of ncmake's `core/image-sources` |
| `IMAGE_IDLE_MIN` | `10` | idle minutes after the last ncmake container run before the images ncmake pulled are removed; also the span from which `make image-clean OLD=1` counts an image ncmake pulled or built as unused |
| `KEEP` | (unset) | `KEEP=1` keeps the images ncmake pulled: the run starts no idle clean-up |
| `keep_extra` | (empty) | additional paths for the shipped file set |
| `php_build_cmd` | auto-detected | PHP-side build command, empty skips |
| `node_build_cmd` | auto-detected | frontend build command, empty skips |
| `NCMAKE` | `$(NCMAKE_DIR)/Makefile-$(NCMAKE_REF)` | path to the core Makefile to include; point it at a local file to bypass the download and run an uncommitted change (development only, see [CONTRIBUTING](https://github.com/ernolf/ncmake/blob/main/CONTRIBUTING.md)) |
| `NCMAKE_REF` | `main` | branch or tag the stub fetches |
| `NCMAKE_DIR` | `$XDG_CACHE_HOME/ncmake`, else `~/.cache/ncmake` | cache location of the shared Makefile, the modules, the retry script, the analysers, the Node.js lines, the npm, corepack and yarn downloads and the tools of the lint module; `make cache-clean` lists and removes its entries |
| `NCMAKE_TTL_MIN` | `1440` | minutes between upstream freshness checks |
| `RETRY_MAX` | `30` | tries of a network call before it fails, see [[Getting started]] |
| `RETRY_PAUSE` | `10` | the longest pause between two tries of a network call; the first pauses are 1, 2 and 5 seconds |
