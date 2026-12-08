# Releasing

The release flow assumes a protected `main` (required checks, no direct pushes), which is good practice anyway:

```mermaid
flowchart LR
    A["make version<br>(on main)"] -- "branch ncmake/release/X.Y.Z<br>bump + lockfile sync + commit" --> B["make changelog<br>review, extend, commit"]
    B --> C[push, PR, merge]
    C --> D["git pull<br>make tag"]
    D -- "signed tag vX.Y.Z" --> E[GitHub release<br>+ tarball asset]
    E --> F["make publish<br>(App Store)"]
```

**`make version`** (run on `main`) prompts for the new version, `X.Y.Z` or a pre-release `X.Y.Z-alpha.N`, `-beta.N` or `-rc.N`, validates it against the latest tag (must be greater, in the order of PHP `version_compare`, which puts `1.2.0-rc.1` before `1.2.0`), branches off into `ncmake/release/X.Y.Z` (branches created by ncmake always carry the `ncmake/` prefix, so they are immediately distinguishable from hand-made branches) and commits the bump there: `appinfo/info.xml`, plus `composer.json`/`package.json` when present, plus the re-synced lockfiles (synced inside the containers, so the bump commit is complete and CI-clean). A git-ignored `composer.lock` of a namespace of bamarni/composer-bin-plugin (`vendor-bin/<name>/`) is removed with its `vendor/` before the sync, so one left from an earlier install cannot hold the sync to a `composer.json` that has changed since; the app's own scripts install the namespaces again during the sync. Screenshot URLs in `info.xml` that are pinned to a release tag move to the new one in the same commit, see [[App Store screenshots]].

**Which update type the version needs.** The [release process of Nextcloud](https://docs.nextcloud.com/server/latest/developer_manual/app_publishing_maintenance/release_process.html) asks for a minor release when an app supports a new Nextcloud major or a new PHP version, or drops one that has reached its end of life, and for a major release when it drops one that is still maintained: the update would no longer run where the app ran before. Before the prompt, `make version` compares the `<nextcloud>` and `<php>` ranges of `appinfo/info.xml` in the working tree with those of the newest tag reachable from HEAD that is no pre-release, and prints what was added or dropped and the least version that calls for:

```text
==> Since v1.2.3: Nextcloud 34, 35 added; PHP 8.1 dropped, past its end of life.
    The release process of Nextcloud calls that a minor release: 1.3.0 or above.
```

A version below it, a pre-release counted by its `X.Y.Z`, asks `[y/N]` with the reason and the link; anything but `y` aborts. The PHP range is the one the server enforces, `<php min-version>` and `max-version`; without `min-version` the PHP floor of `composer.json` stands in, as in the [[Checkout audit]]. Which majors are maintained comes from `data/nextcloud-server.json`, the end of security support of each PHP version from `data/php-schedule.json`, as php.net states it (see [How ncmake understands your app](https://github.com/ernolf/ncmake/wiki/How-ncmake-understands-your-app)); a file that cannot be fetched leaves its comparison out, and `make version` says so.

**`make changelog`** (on the release branch) moves everything under `## [Unreleased]`, together with the conventional commits since the newest version tag that `CHANGELOG.md` does not document yet, into the `## [X.Y.Z]` section for the version in `info.xml`, and inserts it directly below `## [Unreleased]`, together with its `[X.Y.Z]:` link reference to the GitHub release tag (the repository URL is derived from the origin remote). `## [Unreleased]` keeps its heading. Only user-visible changes make it in: `feat` becomes *Added*, `fix` becomes *Fixed*, `perf` becomes *Changed*; build, ci, test, chore, docs, refactor, style, merge commits and the daily Transifex bot commits are left out. The groups follow [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) (Added, Changed, Deprecated, Removed, Fixed, Security), and a group without entries gets no heading. What is already in the file, from an earlier run or written by hand, is kept word for word, so the section can be freely edited and extended before committing. It also prints the exact commit command: while the bump commit from make version is still unpushed, the changelog is folded into it via `git commit --amend --no-edit` (one commit per release); otherwise it suggests a separate `build(release): update changelog for X.Y.Z` commit. `make changelog AMEND=1` runs the amend itself, and `make changelog AMEND=1 PR=1` also pushes the branch and opens the pull request, for a changelog you know is right without reviewing it. A pre-release gets a section of its own, and the release after it lists what came since that pre-release, or `No notable changes since X.Y.Z-rc.N.` when nothing came. Rerunning is safe: an existing section is not duplicated, and when there is nothing to document it says so (add a hand-written section then, for example for translation updates). Until `vX.Y.Z` is tagged, the section stays open: a fix merged after the release branch, before `make tag`, goes in with `make changelog PR=1` on `main`, which adds the new entries and what is under `## [Unreleased]` to the groups of `## [X.Y.Z]`, keeps what the section holds word for word and dates its heading to the day of the run. Once the tag exists, the run writes under `## [Unreleased]` again. It runs `git-cliff` via `npx` in the node container; an app-provided `cliff.toml` overrides the built-in configuration, supplying the groups and their entries, while `make changelog` writes the heading. `make changelog-lint` then shows whether the App Store finds the section, in `CHANGELOG.md` and in every translated `CHANGELOG.<code>.md` (see [[Checkout audit]]).

**`make tag`** (back on `main`, after the merge) refuses to re-tag, refuses a working tree that is not clean — untracked files included, because the release is packed from the checkout — checks the changelog, shows a fat reminder that a tag freezes the current commit, then creates and pushes the **signed** `vX.Y.Z` tag after your confirmation.

The changelog check runs before the confirmation. With the audit module (`make dev-init`) it is `make changelog-lint` ([[Checkout audit]]), which refuses on a `[!]` finding, such as a changelog the App Store would not show this release from, or a pre-release without a section of its own. Without the module, `make tag` refuses when `CHANGELOG.md` has no section for the version. `make tag NO_CHANGELOG_LINT=1` skips the check, for a release that is meant to go out regardless. With the audit module, `make tag` also runs `make secrets-audit SCOPE=shipped` before the confirmation and refuses on a key or a token in what the release ships ([[Checkout audit]]); `NO_SECRETS_AUDIT=1` skips that check.

A pre-release runs through the same steps. Mark its GitHub release as a pre-release; `make tag` reminds you. On the App Store it is a regular release, not a nightly: the server offers a version with a `-` only to the beta, daily and git update channels or with `occ app:update --allow-unstable`. Its changelog section appears on the store page of the stable release, below that release's own section; the page of the pre-release itself shows `## [Unreleased]`, which `make changelog-lint` reports with `[i]`.

When you publish the GitHub release, the shipped release workflow builds and attaches the tarball asset for you [↗](https://github.com/ernolf/ncmake/wiki/Workflows#-the-ncmake-release-workflow); `make dist` produces the same tarball locally if you ever want to attach one by hand. `make sign` (base64 signature) and `make release` (dist + sign) come from the [[App Store]] module.

For an app marked as signed, `make tag` has one more step: after your confirmation it offers to produce `appinfo/signature.json`, the hash list the Nextcloud server's integrity check reads, and names the signature in the tag message so the release workflow can verify it before it packs. The signing key stays on your machine throughout — [[Integrity signature]] has the whole flow.

## The changelog between releases

Without a pending version bump, that is when the version in `info.xml` is the newest tag reachable from HEAD, `make changelog` writes the new entries under `## [Unreleased]` instead, on any branch. `make changelog UNRELEASED=1` does the same with a pending bump. A file without `## [Unreleased]` gets the heading at the top. This is the section the App Store shows for a nightly, and the one `make changelog` moves into the release after `make version`.

Each run takes the commits since the newest version tag reachable from HEAD, so it leaves out every commit a tag already holds. It also leaves out every commit whose entry `CHANGELOG.md` holds, or a commit since that tag added to it: the same line, or the same pull request number `(#N)` at its end. An entry that a commit added is not written again after it was reworded or removed by hand, and a change to `CHANGELOG.md` that documents nothing, such as one to the layout of the older sections, hides no commit from the next run. A `CHANGELOG.md` with uncommitted changes stops the run, because the previous run is not committed yet. Commit the result before the next run:

| Command | Result |
|---|---|
| `make changelog` | writes the entries and prints the commands: `git commit --amend --no-edit` into the unpushed commit they describe, or a `docs(changelog): update the unreleased section` commit of its own |
| `make changelog AMEND=1` | folds the entries into the current commit; refuses when it is already pushed |
| `make changelog AMEND=1 PR=1` | the same, then pushes the branch and opens its pull request with the commit's subject and body |
| `make changelog COMMIT=1` | from `main` or `stable*`: commits on `ncmake/docs/changelog`, one bullet per new entry, and prints the push command |
| `make changelog PR=1` | implies `COMMIT=1`, pushes and opens the pull request |
| `make changelog EOL=lf` | writes the whole file with LF line endings, `EOL=crlf` with CRLF, when `.gitattributes` gives `CHANGELOG.md` no `eol` |

On `stableX.Y` the branch is `ncmake/docs/changelog-stableX.Y`, and the pull request goes against the line. `BODY=<path>` replaces the text below the bullets of the pull request. Like the workflow targets, `COMMIT=1` refuses when the branch already exists locally or on origin, and discards it again when there was nothing to commit; see [[Workflows]]. On any other branch `COMMIT=1` and `PR=1` refuse and name the `AMEND=1` way, which is the one that works there while the commit is unpushed.

`CHANGELOG.md` is written with one line ending: the `eol` that `.gitattributes` gives it (for example `* text=auto eol=lf`), else `EOL=lf` or `EOL=crlf`, else LF. A file with even one CRLF line and neither stops the run, and so does an `EOL=` that contradicts `.gitattributes`. The run names the lines whose ending it changed.

## Maintenance lines

When `main` moves on, for example to 0.8 with a higher Nextcloud floor, users on older servers stay on the previous line. That line gets its own `stable*` branch and its own releases:

```mermaid
flowchart LR
    A["make stable-branch<br>(on main)"] -- "stableX.Y from the<br>newest vX.Y.* tag" --> B[protect the branch]
    B --> C["PRs against stableX.Y<br>(backports, max-version)"]
    C --> D["make version / changelog / tag<br>on stableX.Y"]
    D --> E["GitHub release<br>not marked as latest"]
```

**`make stable-branch`** (run on `main`) lists the release lines that exist as tags, each with its newest tag, and prompts for the line to maintain (`X.Y`). It refuses a line without a tag, the current line of `main`, a newer one, and a `stableX.Y` that exists only locally. For a `stableX.Y` that is on origin already it creates nothing, offers only the steps on `main` described below (translations, dependency updates) and leaves `main` checked out. The branch starts at the newest tag of the line, never at `main`, so it carries nothing that the line never shipped. Before anything is created it shows the Nextcloud and PHP ranges of the app at that tag next to those of `main`. When the line still reaches into the Nextcloud versions `main` covers, it says so: with `main` requiring Nextcloud 34, the line usually ends at 33, and setting `max-version="33"` is the first PR against the new branch. After your confirmation it creates the branch, pushes it and lists the next steps.

**Protect the branch** on GitHub like `main`, so changes reach it only through pull requests.

**Backports** are pull requests against `stableX.Y`. `git cherry-pick -x` records the original commit in the message:

```
git switch -c <branch> stableX.Y && git cherry-pick -x <commit>
```

With the `backport` workflow installed, a comment of `/backport to stableX.Y` on the original pull request does this for you and opens a verified pull request against the line; see [[Backport]].

**Releasing from the line** is the flow above, with `stableX.Y` in place of `main`. `make version` runs on the `stable*` branch, keeps the major.minor of the line and compares against the tags reachable from the branch, so 0.7.4 is valid although 0.8.0 exists. `make changelog` keeps the tags of the other lines out, so it never lists a commit as new that a newer line released. `make tag` runs on `stableX.Y` after the merge and reminds you of the one difference on GitHub: untick **Set as the latest release** when you publish, or the release page shows the older line above the current one.

A `stable*` branch keeps the set of workflows of the tag it started from. The [[workflow updater|Workflow updater]] refreshes those on the line too, through a pull request of its own against `stableX.Y` from `ncmake/ci/workflow-update-stableX.Y`; `make workflows-update PR=1` on `stableX.Y` does the same without waiting for it. A workflow that `main` gained later, for example one whose check the repository rules require, comes over with `make workflows-install W=<name> PR=1` on `stableX.Y`; see [[Workflows]].

**Translations.** An app that syncs its translations through the Nextcloud Transifex bot (it has a `.tx/config`) does not get them on `stableX.Y` by itself. The bot syncs `main`, `master` and the server's current `stable*` branch names. A release line named after the app version is synced only when `.tx/backport` on `main` lists it, one branch per line, and that list then replaces the server's names. Add the branch there through a pull request against `main`, together with a `REUSE.toml` entry next to `.tx/config`. For an app with `.tx/config`, `make stable-branch` offers that change once the branch is pushed. The bot pushes its commits directly, so it needs write access as a collaborator and a bypass on the rule that protects `stableX.Y`, as on `main`; `make stable-branch` prints that step. Once the pull request is merged, `make l10n-check` validates the new line together with the other branches the bot syncs; see [[Translations]].

**Dependency updates.** Every entry of `.github/dependabot.yml` without a `target-branch` checks the manifests of `main` only, so `stableX.Y` gets no Dependabot pull requests by itself. For an app with that file, `make stable-branch` offers a change on `main` that adds a copy of each entry with `target-branch: stableX.Y`, as nextcloud/server does for its branches. Schedule, cooldown, groups and commit message stay as on `main`. Composer copies take patch updates only, every other ecosystem gets no major updates. `github-actions` is not copied, because the workflows of the line stay as they were at its tag. Security updates always run on `main` and reach the line as backports.

**One pull request.** The changes you answer with yes go into one commit on `ncmake/chore/add-stableX.Y` off `main` and one pull request against `main`, so a rule that requires an up-to-date branch does not hold back a second one. `stableX.Y` is checked out again afterwards.

**Ending a line.** `make stable-branch RETIRE=1` lists the `stable*` branches on origin with their newest tag and asks which one to retire. One pull request from `ncmake/chore/retire-stableX.Y` takes it off `.tx/backport` and removes its entries from `.github/dependabot.yml`. `.tx/backport` stays even when it is empty: the bot reads an empty list as `main` and `master` only, while a missing file brings back the server's `stable*` names. Then it asks whether to delete the branch on origin. Tags and releases stay, and `make stable-branch` opens the branch again from its newest tag. A branch that holds no tag, or has commits after its newest tag, is not offered for deletion, and those commits are listed.

**The pull request branches.** Once one of these pull requests is open, `make stable-branch` deletes its local branch, so none is left behind next to `main` and `stableX.Y`. Origin keeps it: `git switch ncmake/chore/add-stableX.Y` fetches it again for a change to the pull request. After the merge, `git pull` on `main` is all that is left. When the push or the pull request fails, the branch stays, since the commit exists only there.
