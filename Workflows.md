# 🤖 CI workflows for ncmake apps

This guide covers everything about GitHub Actions workflows in an ncmake app: the workflow manager that installs and updates them, and the release workflow ncmake ships itself.

> [!TIP]
> **TL;DR** — `make dev-init` once per machine, then `make workflows-list` shows every available workflow with its status, `make workflows-install W="reuse lint-php"` installs the ones you pick, and a `make workflows-update` from time to time keeps them current. Both take an optional `COMMIT=1` (commit on a branch) or `PR=1` (commit and open the pull request). Commit `.github/workflows/` including the `.ncmake-workflows.json` lock file.

- [The developer module](#-the-developer-module)
- [Where the workflows come from](#-where-the-workflows-come-from)
- [The workflows ncmake ships](#-the-workflows-ncmake-ships)
- [Workflows of your own](#-workflows-of-your-own)
- [Further sources](#-further-sources)
- [Listing, installing, updating](#-listing-installing-updating)
- [Committing and opening a PR: `COMMIT` and `PR`](#-committing-and-opening-a-pr-commit-and-pr)
- [Keeping them up to date automatically](#-keeping-them-up-to-date-automatically)
- [The lock file](#-the-lock-file)
- [Placeholders and runner labels](#-placeholders-and-runner-labels)
- [The ncmake release workflow](#-the-ncmake-release-workflow)
- [FAQ](#-faq)

## 🧩 The developer module

The workflow manager is not part of the core Makefile: it is a **developer module**. Someone who clones your app to build and install it never needs it, so it stays out of their `make help`. As the maintainer you fetch the modules once per machine:

```sh
make dev-init
```

This discovers all modules the ncmake repo ships (`mk/*.mk`), caches them next to the core Makefile in `~/.cache/ncmake/` and loads them on every subsequent `make` run — in every ncmake app on this machine. The cache keeps itself current with the same TTL/ETag mechanism as the core Makefile, and `NCMAKE_REF` pins the version, as everywhere. `make dev-clean` removes the modules again; `make help` then shows the plain user target set.

> [!IMPORTANT]
> Like the core Makefile, modules never land in your repository. The only workflow-related file your repo carries is what you deliberately install into `.github/workflows/` — plus its lock file, see below.

## 🌍 Where the workflows come from

The manager knows three sources, and looks them up in this order:

| Source | Content |
|---|---|
| `local` | the folder `.ncmake/workflows/` of your app: [workflows of its own](#-workflows-of-your-own), if it has any |
| `ncmake` | the templates of [ernolf/ncmake-workflows](https://github.com/ernolf/ncmake-workflows), see [below](#-the-workflows-ncmake-ships): the release workflow, the updater, the backport command, the branch cleanup, the dependency updater, the GitHub change watcher, the install test, the profile of a pull request and twenty lint gates |
| `nextcloud` | the official [nextcloud/.github workflow templates](https://github.com/nextcloud/.github/tree/master/workflow-templates): lint-php, lint-info-xml, psalm-matrix, phpunit, reuse, block-unconventional-commits and many more |

Discovery is live: the manager lists the sources via the GitHub API at run time, so a workflow added upstream appears in `make workflows-list` immediately — no ncmake update involved. On a name collision the first listed source wins: a workflow of your own overrides a template of the same name, and an `ncmake` template a Nextcloud one. A source you [add yourself](#-further-sources) ranks between `local` and `ncmake`.

The Nextcloud templates are worth a special note: they are largely **self-configuring**. `lint-php.yml`, for example, computes its PHP version matrix at CI run time from your `appinfo/info.xml` (via the `nextcloud-version-matrix` action, or [the one of ncmake](#the-action-version-matrix) in its place), so the very same file works in every app — the same DRY principle the whole of ncmake is built on. Most templates install without any per-app patching.

## 🧰 The workflows ncmake ships

The `ncmake` source carries twenty-nine workflows. They live in [ernolf/ncmake-workflows](https://github.com/ernolf/ncmake-workflows), which lints them and keeps their actions current with Dependabot, so a template changes without an ncmake release. Seven drive ncmake's own machinery, one installs the app on real servers, one measures what a pull request adds to the requests of a server, and twenty are lint gates that the Nextcloud templates do not cover:

| Workflow | What it does | Check to require |
|---|---|---|
| `release.yml` | builds the release tarball and attaches it to the release, see [below](#-the-ncmake-release-workflow) | — |
| `workflow‑updater.yml` | opens the pull request that keeps the managed workflows current, see [[Workflow updater]] | — |
| `backport.yml` | opens a backport pull request against a maintenance line on a `/backport to <branch>` comment, see [[Backport]] | — |
| `branch‑cleanup.yml` | deletes the head branch after its pull request is merged, see [[Deleting merged branches]] | — |
| `deps‑updater.yml` | opens a pull request every day that updates the vulnerable dependencies of each `stable*` branch, see [below](#-the-workflows-ncmake-ships) | — |
| `dependabot‑ignores.yml` | keeps an ignore entry in `.github/dependabot.yml` for each npm release that a peer in the lock file does not allow yet, see [below](#-the-workflows-ncmake-ships) | — |
| `github‑changes.yml` | opens an issue for a change GitHub announces that concerns the workflows of the repository, see [below](#-the-workflows-ncmake-ships) | — |
| `install‑test.yml` | installs the staged app on the server images of the lowest and the highest major it declares and uses it there, see [[Checkout audit]] | `install-test` |
| `profile.yml` | fails on a request that the head of a pull request breaks or adds database queries to, against its base, and comments the list on the pull request, see [below](#-the-workflows-ncmake-ships) | `profile` |
| `lint‑shell.yml` | `shellcheck` over every tracked shell script | `shellcheck` |
| `lint‑php‑syntax.yml` | `php -l` over the tracked PHP files outside dependency trees, once per PHP version | `lint-php-syntax` |
| `lint‑vue‑imports.yml` | refuses an import of the `@nextcloud/vue` package root instead of a per-component entry point | `@nextcloud/vue root imports` |
| `lint‑web.yml` | ESLint, Stylelint and html-validate over the JavaScript, CSS and HTML of a repository without a `package.json` | `lint-web` |
| `lint‑yaml.yml` | `yamllint` over every tracked YAML file | `yamllint` |
| `lint‑actions.yml` | `actionlint` over every tracked GitHub Actions workflow | `actionlint` |
| `lint‑actions‑security.yml` | `zizmor` over every tracked workflow and action definition | `zizmor` |
| `lint‑containerfiles.yml` | `hadolint` over every tracked Containerfile and Dockerfile | `hadolint` |
| `lint‑markdown.yml` | `markdownlint-cli2` over every tracked Markdown file except the files for coding agents | `markdownlint` |
| `lint‑agents.yml` | the skills, instructions and links written for coding agents, see [[Lint]] | `lint-agents` |
| `lint‑version.yml` | holds the version of `package.json`, `composer.json` and `package-lock.json` against `appinfo/info.xml` | `version files` |
| `lint‑deps.yml` | fails on a shipped dependency with a published vulnerability at a severity threshold, also every day | `lint-deps` |
| `lint‑licences.yml` | fails on a shipped dependency under a licence the app cannot ship | `lint-licences` |
| `lint‑secrets.yml` | fails on a key or a token in the commits of the push or the pull request | `lint-secrets` |
| `lint‑migrations.yml` | fails on a migration the server stops the install or the update on | `lint-migrations` |
| `lint‑ocp.yml` | fails on a call of the public API that a declared Nextcloud major does not have | `lint-ocp` |
| `lint‑routes.yml` | fails on a route to a missing controller method, a route declared twice, a route an earlier route takes every request of and a URL of the frontend no route matches | `lint-routes` |
| `lint‑autoloader.yml` | fails on a class the server cannot load the way the app ships it, and on a package the server ships itself | `lint-autoloader` |
| `lint‑info‑xml‑classes.yml` | fails on a class `info.xml` or `registerSetupCheck()` names that is missing or of the wrong kind | `lint-info-xml-classes` |
| `lint‑openapi.yml` | fails where the committed `openapi*.json` and the OCS routes differ | `lint-openapi` |

The generic lint gates, from `lint-shell` to `lint-version`, find their own work with `git ls-files`, so there is nothing to configure and no path to list, and a repository that has nothing of that kind in it passes instead of failing. Only `lint-version` reads `appinfo/info.xml` and the manifests, and a repository without `appinfo/info.xml` passes it, so they all fit a plain repository just as well as a Nextcloud app.

**`lint-shell`** takes `*.sh` and `*.bash` by extension and every other tracked file by shebang, so an extensionless command in `bin/` is linted too, and it runs `shellcheck -x` so a sourced library of functions is followed instead of being reported as an unknown source.

**`lint-php-syntax`** exists because the Nextcloud template `lint-php.yml` cannot run outside a Nextcloud app: it derives its matrix from `appinfo/info.xml` and calls `composer run lint`. This one needs neither. The different name is deliberate: `ncmake` wins a name collision, so a generic `lint-php.yml` here would silently replace the Nextcloud template in every app that installs it.

The workflow runs `make lint-php-syntax` of the [[Lint]] module, the target you run on your own machine, so both give the same result: the same files, the same PHP versions and the same PHP image for each of them, all in the one job `lint-php-syntax`, whose report goes to the job summary. Which PHP versions are checked is resolved at run time, in this order:

| Order | Source | How to set it |
|---|---|---|
| 1 | the repository variable `PHP_VERSIONS` | `gh variable set PHP_VERSIONS -b "8.2 8.4"` |
| 2 | a `.php-version` file in the repository | one or more versions in the file |
| 3 | in a Nextcloud app, the PHP range of its servers | the floor and the ceiling `make php-compat` derives from `appinfo/info.xml` and the `lib/versioncheck.php` of the servers |
| 4 | the default of the lint module, outside an app | `8.2 8.4`, edited in ncmake |

Spaces, commas and semicolons all separate, and a word that is not digits and dots is refused. Keeping the versions out of the file is what keeps the file byte-identical in every repository: the lock hash goes on matching and the status stays `installed`. Every version is checked in the one job, so the check to require is `lint-php-syntax`, whichever versions it checks.

**`lint-vue-imports`** fails a source file that reaches `@nextcloud/vue` through the package root, because the root pulls the whole library into the module graph and what survives is then a question of tree shaking rather than of what the app asked for. The per-component entry point is the fix:

```js
import NcButton from '@nextcloud/vue/components/NcButton'
```

The workflow runs `make lint-vue-imports` of the [[Lint]] module, the target you run on your own machine, so both give the same result; its report goes to the job summary. The gate matches the specifier in its syntactic context (`from`, `import`, `require(`, `mock(`), so an entry-point path, a commented-out line and a config file that merely names the package in a rule all pass, and `node_modules/` and `vendor/` are skipped. In an app without a frontend it has nothing to check and reports so. What a root import actually costs in delivered bytes is what [[Bundle analysis]] measures.

**`lint-web`** lints the hand-written JavaScript, CSS and HTML of a repository that has no Node project, such as a static site or a few scripts in a tool repository. The Nextcloud templates `lint-eslint` and `lint-stylelint` run `npm ci` and the repository's own lint script, so they need a `package.json`. This workflow runs `make lint-web` of the [[Lint]] module, the target you run on your own machine, so both give the same result: ESLint, Stylelint and html-validate in the versions `data/tools.json` of ncmake names, all three in the one job `lint-web`, whose report names the linter of each finding and goes to the job summary. A repository that does have a `package.json`, at the root or as `js/package.json` of a frontend in `js/`, lints through its own scripts and passes here with a note, so nothing is linted twice. Minified `*.min.js` and `*.min.css` files, the output of a bundler (a `.map` or `.LICENSE.txt` beside the file, or `__webpack_require__` or a `sourceMappingURL` comment in it) and tracked `node_modules/` and `vendor/` trees are skipped. The default ESLint configuration gives `test/` and `tests/` the Node globals.

Without a configuration in the repository each tool uses its recommended set: `@eslint/js` recommended with the browser globals, in a Nextcloud app (`appinfo/info.xml` present) also with the globals of the Nextcloud server as the released `@nextcloud/eslint-config` declares them (`OC`, `OCA`, `OCP`, `t`, `n` and a few more, from `data/nextcloud-eslint.json` of ncmake), `stylelint-config-standard` and `html-validate:recommended`. A configuration in the repository root replaces it: `eslint.config.*`, any Stylelint configuration file, `.htmlvalidate.*` or `html-validate.config.*`. The packages are handed to the tools as the `node_modules` a configuration imports from, so a configuration that imports `@eslint/js` or `globals` resolves them without a `package.json` of its own. A site whose scripts share globals declares them there:

```js
// eslint.config.mjs
import js from '@eslint/js'
import globals from 'globals'

export default [
  js.configs.recommended,
  { languageOptions: { globals: { ...globals.browser, uPlot: 'readonly' } } },
]
```

The `.mjs` extension makes the file an ES module whether or not the repository has a `package.json` that says so.

**`lint-yaml`**, **`lint-actions`** and **`lint-markdown`** each take the repository's own configuration when it has one in the root and otherwise a default set made for GitHub repositories.

- `lint-yaml` runs `make lint-yaml` of the [[Lint]] module and reads the repository's yamllint configuration. Its default is yamllint's own set, except that the `on:` key of a workflow is not a truthy value, long lines are allowed and the `---` document marker is optional.
- `lint-actions` runs `make lint-actions` of the [[Lint]] module, as `lint-actions-security` below runs its target. It lints every YAML file in `.github/workflows/`, in [`.ncmake/workflows/`](#-workflows-of-your-own) and next to a `<name>.properties.json`, which is the layout of a workflow source such as ernolf/ncmake-workflows: a template is checked in the repository it is written in. actionlint reads `.github/actionlint.yaml` when the repository has one; without one it runs with a default that declares the self-hosted runners of Nextcloud, `ubuntu-latest-low` and `ubuntu-latest-assets`, as known labels. actionlint runs shellcheck over the `run:` scripts with the `disable=` and `enable=` of the repository's `.shellcheckrc`; a finding of severity error or warning fails the job, one of severity info or style is shown and passes.
- `lint-markdown` runs `make lint-markdown` of the [[Lint]] module and reads the repository's markdownlint-cli2 configuration. Its default is markdownlint's rule set without the rules GitHub Markdown breaks on purpose: unwrapped prose (MD013), embedded HTML such as badges and sized images (MD033), a license comment before the first heading (MD041), consecutive alerts (MD028), heading anchors with emoji (MD051) and tables without padded pipes (MD060). A heading may repeat under another parent (MD024 `siblings_only`), as a changelog repeats its sections in every release. Tracked `node_modules/` and `vendor/` trees are skipped, and so are the files for coding agents, which `lint-agents` checks.
- `lint-agents` runs `make lint-agents` of the [[Lint]] module over `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, the instructions and rules of Copilot, Cursor, Windsurf, Cline and Kiro, `.agents/`, `.claude/` and every skill: a skill the Agent Skills specification rejects, a relative link to no file and a Claude Code stub that differs from its skill fail the job, the markdownlint rules that matter to an agent are reported. It takes no configuration of the repository. See [What lint-agents checks](https://github.com/ernolf/ncmake/wiki/Lint#-what-lint-agents-checks).

**`lint-containerfiles`** picks a file by its name: `Containerfile` or `Dockerfile`, alone or with a suffix or prefix such as `Dockerfile.dev` or `app.Containerfile`. hadolint runs shellcheck on every `RUN` and reads the repository's hadolint configuration when there is one. The workflow runs `make lint-containerfiles` of the [[Lint]] module, which fetches the hadolint release `data/tools.json` of ncmake names and checks it against its digest, so the runner lints with the version your own machine uses.

**`lint-actions-security`** runs `make lint-actions-security` of the [[Lint]] module, the target you run on your own machine, so both give the same result: zizmor offline over the workflows `lint-actions` lints and every tracked `action.yml`, with the repository's zizmor configuration when there is one. Findings of medium and high severity fail the job, and the report goes to the job summary. The job fetches the ncmake bootstrap into the runner's temp directory, so a repository needs none of its own. The repository variable `ZIZMOR_CODE_SCANNING` set to `true` adds a job that uploads the findings to code scanning; only that job holds `security-events: write`.

**`lint-version`** runs `make lint-version` of the [[Lint]] module the same way. It fails when `package.json`, `composer.json` or `package-lock.json` states a version other than `appinfo/info.xml`, compared as written, or when one of them is not valid JSON. `make version` bumps them all in one step, so the gate catches a bump made by hand.

**`lint-deps`**, **`lint-licences`**, **`lint-secrets`**, **`lint-migrations`**, **`lint-ocp`**, **`lint-routes`**, **`lint-autoloader`**, **`lint-info-xml-classes`** and **`lint-openapi`** are the gates of the [[Checkout audit]]. Each runs its audit target on the checkout, the target you run on your own machine, fails on its own `[!]` findings only and lists them in the job summary. None needs a build. A repository without `appinfo/info.xml` passes all of them but `lint-secrets`, which reads the history of any repository.

- `lint-deps` runs `make deps-audit` and fails on a vulnerable shipped dependency at the severity of the repository variable `LINT_DEPS_SEVERITY` or above: `critical`, `high`, `medium`, `low` or `info`, `high` without it (`gh variable set LINT_DEPS_SEVERITY -b medium`). An advisory without a severity fails at every threshold. The workflow also runs every day, because an advisory published tomorrow concerns today's release. A schedule runs on the default branch only, so that daily run audits the default branch and every `stable*` branch that carries `.github/workflows/.ncmake-workflows.json`, each as a job of its own named after the branch, `lint-deps (stable0.7)` for example. The log and the job summary of a public repository are public, so they name the package, the version, the lock file, the severity, the fixed version and the advisory ids, never the text of an advisory.
- `lint-licences` runs `make deps-audit NO_ADVISORIES=1` and fails on `licence-incompatible`, `licence-non-free` and `licence-missing`.
- `lint-secrets` runs `make secrets-audit SCOPE=history` over the commits of the push or the pull request, not over the whole history, so an old leak that was revoked does not block every run. A push whose previous tip is not in the history, a new branch or a force push, scans every commit. gitleaks redacts, so the log and the job summary name the rule, the file, the line and the commit, never the secret; `make secrets-ignore` silences a finding that is revoked and meant to stay.
- The others run `make php-audit`, each with every place in the job summary:
  - `lint-migrations` fails on the `[!]` findings of the `migration-*` rules.
  - `lint-ocp` fails on `ocp-missing` and `ocp-since-above-min`.
  - `lint-routes` fails on `route-target-missing`, `route-duplicate`, `route-shadowed` and `frontend-url-without-route`, and on `route-unreferenced` once the repository variable `LINT_ROUTES_UNREFERENCED` is `true` (`gh variable set LINT_ROUTES_UNREFERENCED -b true`). It is off by default, because a client outside the app calls routes the analyser cannot see. A GET route with `NoCSRFRequired`, which a link or a bookmark opens, is `link-unreferenced` instead and never fails it.
  - `lint-autoloader` fails on the `[!]` findings of `autoloader-*`, on `namespace-mismatch`, `psr-0` and `vendor-shadows-server`.
  - `lint-info-xml-classes` fails on `info-xml-class-missing`, `info-xml-class-wrong-type`, `setup-check-wrong-type` and `repair-expensive-step`.
  - `lint-openapi` fails on `openapi-drift`. It compares the routes with the committed specification and does not generate it, so unlike the `openapi` workflow of nextcloud/.github it needs neither psalm nor openapi-extractor in the app.

**`deps-updater`** covers what Dependabot leaves out. Dependabot opens a security update only for an advisory it raised an alert for, and only on the default branch, and its version updates of npm reach the direct dependencies only. So a vulnerable package deeper in the npm lock file of a `stable*` branch stays until someone updates it, and on the default branch too whenever the alert does not come. Every day the workflow runs `make deps-audit FIX=1` on the default branch and on each `stable*` branch that carries `.github/workflows/.ncmake-workflows.json`, and opens a pull request from `ncmake/deps/security-update-<branch>` when that changed a lock file or `package.json`. It uses the [[GitHub App]] of the workflow updater, so the commit is verified and signed and the gates, `lint-deps` among them, run on the pull request. The dev dependencies are updated the same way. Where a package further up keeps a package from its fix, a newer release of that holder that lets the fix in is updated with it, and for npm an override in `package.json` moves it within its major below that holder; one that no longer matches a holder in the lock file is removed again. Otherwise a package whose fix a constraint excludes goes only as far as the constraint allows, to a release that fixes some of its advisories where there is one: widening the constraint, or a new major, is the maintainer's decision. The pull request names each package with its locked versions, the release each update took it to and what is left vulnerable, the holders lifted with it and the overrides written or removed, never the text of an advisory; `@ncmake-updater rebase` rebuilds it on the current base, and its branch is deleted after the merge. Once its base got the update another way, through Dependabot or by hand, the next run closes it and deletes its branch.

**`dependabot-ignores`** keeps Dependabot away from an npm release that the lock file cannot take yet. npm 7 and newer stop `npm ci` with ERESOLVE when a package names a peer dependency in a range the installed version is outside of, so a version update to such a release fails, and with groups the whole group, the updates that would work as well. A `@dependabot ignore` comment holds the release back, but Dependabot keeps it apart from `.github/dependabot.yml`, where nothing notices when the peers allow the release. Every day the workflow takes, for each dependency in `package.json` of a directory that an npm entry without `target-branch` names, the latest dist-tag on the npm registry. A package of the lock file that names the dependency as a peer and allows that release in none of its releases from the locked one to its latest holds it back. The workflow then writes an ignore entry into that npm entry, marked with the comment `# ncmake: until its peers allow it`, for every release from the first one above the newest release these peers allow, `versions: [">= 18.0.0"]` for example, so updates within the allowed range still come. The next runs move the bound when the peers move and remove the entry once they allow the latest dist-tag. An entry without the comment is the maintainer's: the workflow leaves it and its dependency alone. Only `package-lock.json` and `npm-shrinkwrap.json` are read. The changes go into one pull request from `ncmake/deps/dependabot-ignores` through the [[GitHub App]] of the workflow updater, which names for each dependency the packages holding it back with their ranges; a run with nothing left to change closes it, and its branch is deleted after the merge. A release held back by a `@dependabot ignore` comment stays held back until `@dependabot unignore <dependency>` on a grouped or a security update pull request of Dependabot lifts it, which closes that pull request and opens a new one; once the entry is in the file, lift the comment, so that the release comes when the entry goes.

**`github-changes`** reads the [GitHub changelog](https://github.blog/changelog/) four times a day, so that a change GitHub announces ahead does not catch the workflows unprepared. It opens an issue labelled `github-change` for

- an entry that retires something in Actions, whatever it names;
- any other entry but a release or an improvement that names an event, an action or a runner label of the workflows the repository maintains itself: those in `.github/workflows/` the manager does not manage, those in [`.ncmake/workflows/`](#-workflows-of-your-own) and the templates next to a `<name>.properties.json`. A managed copy is watched where its template lives. A repository with managed copies only has nothing to watch: the job ends once it has listed the workflows, without reading the changelog, until the repository has a workflow of its own.

When the title of an entry names an event with a `_` in its name, such as `pull_request_target`, or an action `owner/repo` that the entry also has in code or links, only that subject decides, for an entry that retires something in Actions too. The issue opens when a workflow uses the subject and lists it alone; when none does, there is no issue and the log of the run says so. A plain event such as `push` is also an English word and does not count in a title.

Each entry gets one issue, also once that is closed. The issue links the entry and lists what it names in which file, without quoting it, and is assigned to the owner when that is a user.

**`profile`** asks of a pull request what [`make profile`](Checkout-audit#-what-profile-measures) asks of a release. It builds the base the pull request is merged into and the head with `make build`, packs the base with `make dist` and runs `make profile` with the base as `PREVIOUS`, so the same requests reach the server image of the highest declared major without the app, with the base and with the head, the GET routes of the app and `profile_requests` among them. A request that runs more database queries with the head than with the base, with a frame of the app in the backtrace of an added one, fails the job, and the job summary lists each with the added SQL and that frame. So does a request that fails worse with the head than with the base, `request-broken-since`: with an error where there was none, or with a server error where there was a client error, also one the server records no profile for; the job summary lists it with both statuses. Only the counts and the status are compared, never the times, so a slow runner fails nothing. A head the server could not measure fails the job as well. A base without `appinfo/info.xml`, one that does not build and one that does not enable on that server leave the comparison out with a note; the other findings of `make profile` stay in the report and fail nothing. The list also goes into a comment on the pull request: a run whose head breaks a request or adds queries makes it, and each later run updates it, also once the head does neither any more. A job of its own writes it, the only one that holds `issues: write` and `pull-requests: write`, and it runs nothing of the app; a pull request from a fork, whose token cannot write, gets the job summary only.

**When the network fails.** Every call of the jobs to GitHub with gh, git or curl runs through the retry script of ncmake, on the terms [[Getting started]] describes; a job that makes one fetches the script first. That fetch, and the fetch of the ncmake bootstrap, come before the script and use curl's own retry: `RETRY_MAX` tries within `RETRY_MAX_TIME` seconds, the pause doubling from one second, whatever failed, a missing file too. Every workflow takes `RETRY_MAX`, `RETRY_PAUSE` and `RETRY_MAX_TIME` from the Actions variables of the same names, with the defaults 30, 10 and 600; a repository sets them under Settings → Secrets and variables → Actions → Variables. Where a missing branch, file or label is an answer, the job asks with curl, whose HTTP 404 the script takes as that answer; a failed gh call may be a lost connection as well. The calls of `dependabot-ignores` to the npm registry run through the script too, and a package the registry does not know is such an answer. The issue of `github-changes` is created once per run, since a second try could open it twice; the next run tries again. A comment or a reaction of `backport` and of the updaters is tried again, so one whose answer was lost may show twice.

### The action `version-matrix`

A workflow that tests an app against several servers needs to know which ones. The action `version-matrix` of ernolf/ncmake-workflows reads the Nextcloud and the PHP range from `appinfo/info.xml` and sets the server branches, the PHP versions and ready-made matrices as outputs:

```yaml
- name: Get version matrix
  id: versions
  uses: ernolf/ncmake-workflows/version-matrix@<commit> # main
```

Pin it to a commit of `main`: `lint-actions-security` fails on an action that is not pinned. The version data is read fresh at every run whatever commit that is.

Its inputs and outputs are those of `nextcloud-libraries/nextcloud-version-matrix`, so in a workflow of your own only the `uses:` line changes. What differs is where the versions come from: `data/nextcloud-server.json` and `data/php-schedule.json` of ncmake, which a daily workflow generates from the sources of the server and of PHP, fetched at every run with the retry of ncmake. The [action.yml](https://github.com/ernolf/ncmake-workflows/blob/main/version-matrix/action.yml) lists every input and output.

In the templates of `nextcloud/.github` the manager puts it in place of the original, pin included, as [`wf_own_matrix`](#-placeholders-and-runner-labels) decides. Never swap the line in an installed file by hand: it then counts as `modified` and is no longer updated.

## 🏠 Workflows of your own

A workflow that only your app needs lives in the folder `.ncmake/workflows/` of the app, as `<name>.yml`, optionally with `<name>.properties.json` next to it for the description in `make workflows-list`:

```json
{
    "name": "Check the fixtures",
    "description": "Validate the test fixtures against the schema"
}
```

`make workflows-install W=<name>` installs it into `.github/workflows/` like any template: placeholders are substituted, runner labels rewritten, the lock records it with the source `local`. The folder is read from the checkout, so it needs no network and no configuration; `wf_local_dir` in `ncmake.mk` names another folder.

The point of the folder is that Dependabot can keep it current without ever touching `.github/workflows/`. With any directory other than `/`, Dependabot reads only the YAML files of that one directory:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: "/.ncmake/workflows"
    schedule:
      interval: weekly
```

A change there shows as `update available`, and `make workflows-update`, or the [[workflow updater|Workflow updater]], installs it. The managed files in `.github/workflows/` stay as the manager wrote them, so they never turn `modified`. Once such a workflow is generic, it belongs in ernolf/ncmake-workflows.

## ➕ Further sources

Any GitHub repository with the same layout, `workflows/<name>.yml` and optionally `workflows/<name>.properties.json`, is a source in one line of `ncmake.mk`:

```make
wf_sources += acme/ncmake-workflows
wf_sources += acme/ci@v2:templates
```

The form is `owner/repo[@ref][:dir]`; `dir` defaults to `workflows` and `ref` to the default branch of the repository. A source you add ranks after `local` and before `ncmake` and `nextcloud`, in the order you add them. A source runs code in your CI, so the manager reads only the sources you name, never any it finds on its own, and the lock hash shows when an installed file drifts from what was fetched.

For anything not shaped like a GitHub repository, add a name instead and define its two URLs, the listing (GitHub contents API format) and the prefix the files are downloaded from:

```make
wf_sources += mine
wf_src_mine_list = https://api.github.com/repos/acme/ci/contents/templates?ref=main
wf_src_mine_raw  = https://raw.githubusercontent.com/acme/ci/main/templates
```

## 📋 Listing, installing, updating

```sh
make workflows-list
```

prints every workflow of every source with its status:

| Status | Meaning |
|---|---|
| *(empty)* | available, not installed |
| `installed` | installed and identical to the recorded state, upstream unchanged |
| `update available` | upstream changed since the install — `workflows-update` picks it up |
| `modified` | you edited the local file — never overwritten by `workflows-update` |
| `missing` | in the lock file but deleted locally — reinstalled by `workflows-update` |
| `unmanaged` | present in `.github/workflows/` but not installed through ncmake |
| `gone upstream` | managed, but the source no longer offers it |

```sh
make workflows-install W="reuse lint-php lint-info-xml"
```

fetches the named workflows (the `.yml` suffix is optional), substitutes [placeholders](#-placeholders-and-runner-labels), writes them into `.github/workflows/` and records them in the lock file. Installing over an existing file overwrites it — that is also how you adopt an `unmanaged` file into management, or reset a `modified` one back to upstream.

```sh
make workflows-update
```

brings every managed workflow to the current upstream state in one go: outdated and missing files are reinstalled, locally modified ones are skipped with a note, current ones are left alone. Off the `stable*` branches it also installs the lint workflows the repository lacks whose make target would find a tracked file to check, as `make lint-applicable` prints them: a repository that gains shell scripts gains `lint-shell`. A file of that name that ncmake does not manage stays. After installing or updating, review the diff and commit:

```sh
git add .github/workflows/
```

## 🌿 Committing and opening a PR: `COMMIT` and `PR`

By default both `workflows-install` and `workflows-update` do exactly one thing: they rewrite the files in `.github/workflows/` and leave the commit to you. That is deliberate — it is what the [[automatic updater|Workflow updater]] drives, so the plain form must stay side-effect-free. When you want the full move in one step, two flags take you the rest of the way. They work identically on **both** targets:

| You run | Refresh files | Branch + commit | Push | Open PR |
|---|:---:|:---:|:---:|:---:|
| `make workflows‑update` *(default)* | ✅ | | | |
| `make workflows‑update COMMIT=1` | ✅ | ✅ | | |
| `make workflows‑update PR=1` | ✅ | ✅ | ✅ | ✅ |
| | | | | |
| `make workflows‑install W="…"` *(default)* | ✅ | | | |
| `make workflows‑install W="…" COMMIT=1` | ✅ | ✅ | | |
| `make workflows‑install W="…" PR=1` | ✅ | ✅ | ✅ | ✅ |

**`COMMIT=1` — commit on a branch, stop before pushing.** Starting from `main` or a `stable*` branch, it creates the branch (`ncmake/ci/workflow-update` for update, `ncmake/ci/workflows-install` for install), refreshes or installs there, and commits with a `Signed-off-by`. The commit message is a fixed first line plus **one bullet per file that actually changed**, read straight from the staged diff:

```text
ci: update managed CI workflows from upstream

- reuse.yml
- lint-php.yml
```

Then it **prints the exact `git push` command and stops** — nothing leaves your machine. This is the whole point of the separate flag: you can inspect the commit, `git commit --amend` to add or adjust something, and push when you are ready. If nothing changed, the branch is discarded and the branch you started from is left untouched.

Before it starts, it checks that the branch does not already exist — locally or on `origin`. If it does, it **stops immediately**, without refreshing, committing or pushing, and tells you how to proceed: a branch on `origin` may carry an open pull request, or be a merged one that was never deleted. Either merge or close its pull request, or delete the branch (`git push origin --delete <branch>`), then run the target again. It never deletes a branch for you, since an existing one may well be intentional.

**`PR=1` — commit, push, open the pull request.** It implies `COMMIT=1` (so everything above happens), then pushes the branch and opens the PR with the [[GitHub CLI|GitHub PAT]]. The pull request targets the branch you started from. The commit's first line becomes the PR title. The body is the same bullet list, a horizontal rule, and below it one paragraph per workflow with the description its source gives, followed by a sentence on what ran. `BODY=<path>` replaces the text below the rule with the content of that file, which keeps markdown and backticks intact where a command line would not. `PR=1` needs `gh` installed (`make gh-install`) and authenticated (`gh auth login`); if either is missing you get a clear message and the commit still waiting on its branch with the push command shown, so nothing is lost. After you merge the pull request its `ncmake/ci/…` branch stays around unless you have GitHub remove merged branches for you — see [[Automatically deleting merged branches|Deleting merged branches]].

> [!IMPORTANT]
> The commit is signed from **your** git config (`commit.gpgsign = true`), exactly like `make version`. If your branch protection requires verified signatures, set that up once (`git config --global commit.gpgsign true` and a configured signing key) or the pushed commit cannot be merged.

**On a maintenance branch.** A `stable*` branch keeps the workflows of the tag it started from ([Maintenance lines](https://github.com/ernolf/ncmake/wiki/Releasing#maintenance-lines)). When `main` gained a workflow later, for example one whose check your repository rules require, bring it over on the line:

```
git switch stable0.7
make workflows-install W=phpunit-mariadb PR=1
```

On `stableX.Y` the branch carries the line as a suffix, here `ncmake/ci/workflows-install-stable0.7`, so it never collides with a branch for `main` that is still open, and the pull request goes against `stable0.7`. The automatic updater below opens the same pull request on the line by itself; `make workflows-update PR=1` there is for a refresh without waiting for it.

For the unattended equivalent of `PR=1` — a signed, verified PR opened for you on a schedule with no local `gh` — see the automatic updater next.

## 🔄 Keeping them up to date automatically

Running `make workflows-update` by hand works, but ncmake also ships a workflow that does it for you. The [[workflow updater|Workflow updater]] runs `make workflows-update` on a daily schedule and opens a pull request whenever a managed workflow or the [[bootstrap stub|Getting started]] has changed upstream. It is what replaces Dependabot for `.github/workflows/`. See **[[The workflow updater|Workflow updater]]** for installing it and the one-time token it needs.

## 🔒 The lock file

`.github/workflows/.ncmake-workflows.json` records, per managed workflow, the source it came from, the upstream blob sha at install time and the hash of the installed content. Those two fingerprints are what makes the status column possible: a differing upstream sha means `update available`, a differing content hash means `modified`.

The recorded hash is the hash of the file **as written** — after placeholder substitution and the runner rewrite below. Those transforms are deterministic, so a re-install of an unchanged upstream produces the identical bytes and the status stays `installed`; only a real upstream change or a hand edit moves it.

Next to the lock the manager writes `.ncmake-workflows.json.license`, a [REUSE sidecar](https://reuse.software/spec/) that licenses the generated JSON (which cannot carry an SPDX header of its own). It defaults to `CC0-1.0` — the license Nextcloud apps put on generated files — with a copyright line of the year and the first `<author>` of `appinfo/info.xml`, both read at generation time, so the line names the app's own author and a file regenerated in a later year updates on its own; without an `<author>` it has no copyright line. Override `wf_lock_license` and `wf_lock_copyright` in `ncmake.mk`. This keeps `make reuse` green without any `REUSE.toml` edit.

**Commit the lock file and its `.license` sidecar.** They contain no secrets, and with them in the repository every machine — and every co-maintainer — sees the same status and can run `workflows-update`. Without the lock the manager would consider all workflows `unmanaged`.

## 🔤 Placeholders and runner labels

GitHub's workflow templates may contain the placeholders that the README of [actions/starter-workflows](https://github.com/actions/starter-workflows) lists: `$default-branch`, `$protected-branches` and `$cron-daily`. The manager substitutes this one at install time:

| Placeholder | Replaced with |
|---|---|
| `$default‑branch` | the default branch of your origin remote (falls back to `main`) |

`$protected-branches` and `$cron-daily` are left as-is and reported with a warning — you edit the file manually and the manager treats your edit as `modified` from then on. Everything else in the files — `${{ ... }}` expressions, shell variables in `run:` blocks, also one followed by a hyphen such as `$tag-php` — is none of the manager's business and passes through untouched.

**Runner labels.** The Nextcloud templates run on the org's own runner pool, whose labels `data/github-runners.json` of ncmake names, taken from the workflows of nextcloud/.github and nextcloud/server. These are configured at the organization level and are therefore *org-scoped*: a repo outside that org has no such runner, so a job on that label would queue forever and never turn green. On install the manager rewrites each of them to `ubuntu-latest`, the runner GitHub hosts for every repository.

**Whether to rewrite is decided automatically** from the owner of your `origin` remote. A repo *inside* the org that owns those runners keeps the labels (it really has them); every other repo gets the rewrite. So a `nextcloud/…` repo and your own `you/…` repo both do the right thing with no configuration. The org is `wf_runner_org` (default `nextcloud`); the rules are `wf_runner_rewrite` (space-separated `old=new` pairs). Override either in `ncmake.mk`:

```make
wf_runner_org     = my-org          # keep the org labels for repos under my-org
wf_runner_rewrite =                 # or: never rewrite, regardless of owner
wf_runner_rewrite = big=small a=b   # or: your own rewrite rules
```

The rewrite is applied before the file is hashed, so it is invisible to the status model — a rewritten file is still `installed`, and `workflows-update` keeps it so.

**Version matrix.** Fifteen of the Nextcloud templates compute the versions they test against with the action `nextcloud-libraries/nextcloud-version-matrix`. The manager can put [the action `version-matrix`](#the-action-version-matrix) of ncmake in its place, in every workflow it installs. One setting in `ncmake.mk` decides:

```make
wf_own_matrix = 1   # the version matrix of ncmake
wf_own_matrix = 0   # the one the template names
```

Without the line, a repo of the `nextcloud` org keeps the original and every other repo gets the one of ncmake. Unlike the runner labels, which only exist inside the org, both actions work everywhere, so either value is fine in any repo. Commit the line, and the workflow updater follows it too. A fork counts by its own owner, unless `ncmake.mk` has the line.

The setting can change at any time, in both directions: `workflows-list` then shows the files with the other action as `update available`, and `workflows-update`, or the next pull request of the updater, converts them. Locally modified files are skipped as always. The action of ncmake is pinned to the newest commit that changed it, recorded as `version-matrix` in the lock file, and `workflows-update` moves the pin along.

**Template fixes.** A template can carry a defect that upstream has not fixed yet. ncmake fixes the ones it knows of on install, for every repository, and prints each fix. `psalm.yml` and `psalm-matrix.yml` append `--threads=1` to `composer run psalm`, whose script in the app often sets `--threads` itself; psalm 7.5 and later abort on the repeated option, so the fix drops the one of the template ([ncmake#515](https://github.com/ernolf/ncmake/issues/515)). `workflows-update` reinstalls an installed file that still lacks a fix, even when its template is unchanged. When a template no longer has the text a fix replaces, the install warns: upstream has changed it, and the fix goes from ncmake.

> [!TIP]
> This is why the templates are installed through the manager rather than copied by hand: the same fetch that finds updates also localizes the org-specific bits (branch name, runner labels) and keeps the file REUSE-compliant.

## 🚢 The ncmake release workflow

`release.yml`, one of the templates of the `ncmake` source, builds the release tarball in CI. It carries no app-specific data: the shipped file set comes entirely from ncmake (keep model + `.nextcloudignore`), so the file is byte-identical across all ncmake apps.

The workflow triggers on `release: published` (attaches `<app_id>-<version>.tar.gz` to the release) and on `workflow_dispatch` (produces the same tarball as a downloadable artifact for inspection, without publishing). The whole build is `make build` and then `make dist`; the tarball is located by glob, so nothing in the file names the app.

For an app marked as signed it does two more things on a published release. It reads the gist id out of the tag message and fetches `appinfo/signature.json` from there — unauthenticated, so nothing about signing needs a secret or a wider permission — and it runs `make integrity-check` in front of `make dist`, so nothing is packed that did not verify. It takes the file from the raw URL of the gist under the owner of the repository, which the limit of 60 anonymous API requests an hour does not touch, and asks the gists API only for a gist of another account. A release whose tag names no signature while `.ncmake/certificate.crt` is committed fails the job instead of attaching an unsigned tarball. It also prints the age of the tag into the job summary. The full flow, and why the signing key stays out of CI: [[Integrity signature]].

`make` runs on the runner host, not in a job container: `ubuntu-latest` already carries podman (which ncmake uses for the build containers) plus git, curl, rsync, tar and python3, so the workflow needs no `setup-*` steps and no toolchain of its own. The build runs in a job that may only read the repository, because it runs the app's composer and npm steps. It hands the tarball over as an artifact to a second job, run for a published release only, which holds `contents: write` for the upload and runs nothing but the download and `gh release upload`. No secrets beyond the automatic `GITHUB_TOKEN`.

Like the bootstrap stub, the file carries ncmake's MIT header and is committed verbatim; the `LICENSES/MIT.txt` you already have for the stub covers it for REUSE.

## ❓ FAQ

**Which workflows should a typical ncmake app install?** The set the ncmake reference apps use: `release`, `workflow-updater`, `branch-cleanup` and `lint-shell` from the `ncmake` source, plus `reuse`, `lint-php`, `lint-info-xml`, `lint-php-cs`, `psalm-matrix` and `block-unconventional-commits` from the Nextcloud templates. Apps with a frontend add `lint-eslint`, their node workflow and `lint-vue-imports`; apps with PHPUnit tests add a phpunit template. A repository that is not a Nextcloud app takes `lint-php-syntax` in place of `lint-php`, and `lint-web` when it carries JavaScript, CSS or HTML without a `package.json`.

**Can I keep hand-written workflows next to the managed ones?** Yes. Files the manager did not install show up as `unmanaged` in the list and are never touched by `workflows-update`.

**How do I pin the workflow versions?** The lock file already pins what is installed — nothing changes until you run `workflows-update` or `workflows-install`. The `ncmake` source reads `main` of ernolf/ncmake-workflows; `NCMAKE_WORKFLOWS_REF=<ref>` reads another branch or a tag instead, and `@<ref>` does the same for a source of your own.

**What about private repos or API rate limits?** The listing costs one GitHub API call per remote source; anonymous, that is 60 requests per hour per IP, which is plenty for the occasional list/install. Where the environment offers `GITHUB_TOKEN` or `GH_TOKEN`, the manager sends it and the limit is 5000. The downloads themselves come from raw.githubusercontent.com and are not rate-limited in that way.
