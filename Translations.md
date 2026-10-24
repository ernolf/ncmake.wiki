# 🌐 Translations

Nextcloud apps get their translations from Transifex through the Nextcloud translation bot, which pushes them into the repository. Joining that sync is a checklist, the [translation request](https://github.com/nextcloud/docker-ci/issues/new?template=---request-translations.md) at nextcloud/docker-ci, and most of what it asks the repository to carry follows from what ncmake reads anyway: the app id from `appinfo/info.xml`, the build outputs from `.gitignore`. Two targets in the translations module cover the repository side. Transifex itself is not touched: no API call and no token, the sync stays with the bot.

> [!TIP]
> **TL;DR:** `make dev-init` once per machine, then `make l10n-init PR=1` writes `l10n/.gitkeep`, `.l10nignore` and `.tx/config`, covers them in `REUSE.toml` and opens the pull request. Once it is merged, `make l10n-check` validates the setup the way the Nextcloud check of the request does, on every branch the bot syncs. Then invite the bot and open the request, as `l10n-init` prints.

- [What l10n-init writes](#-what-l10n-init-writes)
- [The steps outside the repository](#-the-steps-outside-the-repository)
- [What l10n-check checks](#-what-l10n-check-checks)
- [Maintenance lines](#-maintenance-lines)
- [FAQ](#-faq)

## 📝 What l10n-init writes

`make l10n-init` writes each of the three files the bot needs that is missing, and leaves every file that already exists as it is:

| File | Content |
|---|---|
| `l10n/.gitkeep` | empty; the translation tool finds the app by its `l10n/` directory |
| `.l10nignore` | the trees the string extraction must skip: `js/` and `vendor/` where `.gitignore` marks them as build output or they exist, `vendor-bin/` where it exists |
| `.tx/config` | the template of the translation request, with the app id as the resource and in the names of the `.po` and `.pot` files |

The app id in `.tx/config` is the one from `appinfo/info.xml`, not the name of the checkout, because that is the name the translation tool gives the `.pot` file it writes. A resource or file name that differs from it makes the sync fail.

Where the app has a `REUSE.toml`, the new files join the annotation that already covers one of the sync files, `.tx/config` or `.tx/backport` for example. Without such an annotation they get one of their own, under the copyright and license that `REUSE.toml` states in its header comment. When the header states neither, `l10n-init` says so and leaves the annotation to you, so `make reuse` names what is still missing.

Without flags it only writes the files and prints the `git add` line for them. `COMMIT=1` commits them with `-s` on the branch `ncmake/l10n/init` without pushing, and `PR=1` also pushes and opens the pull request through gh, as the other writing targets do ([[Workflows]] explains the flow).

## 🤝 The steps outside the repository

Two steps of the checklist are settings on GitHub, and `l10n-init` prints them after the files:

1. **Invite the bot.** It pushes the translations with its own account, so for an app outside the nextcloud organisation `nextcloud-bot` needs write access as a collaborator. `l10n-init` prints the `gh api` command that sends the invitation.
2. **Let it past the branch rules.** Once it has accepted: the bot pushes its commits directly, without a pull request. Add it to the bypass list of the ruleset that protects `main`, mode **Exempt**. Classic branch protection has no such list, so a branch under it cannot take the bot's pushes; see the [Nextcloud documentation of the setup](https://docs.nextcloud.com/server/latest/developer_manual/basics/front-end/l10n.html#setup-of-the-transifex-sync).

Then open the translation request and work through its checklist; `make l10n-check` before that shows whether the repository side holds.

## 🔍 What l10n-check checks

Before the first sync, Nextcloud runs `translations/validateSyncSetup.sh` of nextcloud/docker-ci against the repository. That script clones over ssh and cannot run on your machine as it is, so `make l10n-check` runs its steps instead, on what origin has after a `git fetch`:

- **The branches** are `main`, `master` and those `.tx/backport` on `main` lists, or without that file the default list of the script, which follows the server's `stable*` branches and is read from the script at run time. Each counts as far as origin has it.
- **Per branch** it checks that `.tx/config` and `l10n/.gitkeep` exist and notes a missing `.l10nignore`. Then it runs the translation tool's `prepare-source-validation` and `validateTranslationFiles.sh` over a copy of the branch, in the image the bot itself runs in, `ghcr.io/nextcloud/continuous-integration-translations`. The validation is the Nextcloud one, not a copy that drifts.

The copy is a full checkout of the branch under `build/cache/l10n-check/`, because the translation tool writes its source files and `translationfiles/` into the app it reads. It is taken through a separate git index, so a file that `.gitattributes` marks `export-ignore` is checked too.

On top of the script it reports what makes a sync fail or extract the wrong strings without any message:

- an `.l10nignore` that does not exclude `js/`, `vendor/` or `vendor-bin/` under the same rule `l10n-init` applies. A line with a carriage return, trailing blanks or a leading slash is named on its own: the tool compares each line unchanged with paths relative to the app root, so such a line never matches
- a `.tx/config` whose resource, `file_filter` or `source_file` does not name the app id
- a `.tx/backport` entry that is not a `stable*` branch, or that origin does not have

Findings are marked `[!]` for what is worth fixing and `[i]` for what is worth knowing. A `[!]` or a failed validation makes the target exit non-zero, once every branch is checked. It writes nothing into the checkout and needs podman or docker; `RUNTIME=bare` stops with an error, since the validation runs in the image.

## 🌿 Maintenance lines

The bot syncs a release line named after the app version, `stable0.7` for example, only when `.tx/backport` on `main` lists it, and that list then replaces the server's branch names. `make stable-branch` offers the pull request that adds the new branch ([[Releasing]] has the details). Once it is merged, `make l10n-check` checks the new line with the others, and the ruleset bypass for the bot has to cover the new branch as well.

## ❓ FAQ

**Does ncmake run the sync?** No. The bot syncs on Nextcloud's side; ncmake prepares the repository and checks it.

**Can I edit the files after `l10n-init`?** Yes. They are ordinary committed files, and `l10n-init` never overwrites one. `l10n-check` holds an edited file against the same rules.

**My app commits its built `js/`. Does it still go into `.l10nignore`?** Yes. The extraction reads every file it is not told to skip, the bundle included. That is why `js/` counts whether it is git-ignored or committed.

**Why does `l10n-check` pull an image?** The validation runs the translation tool and gettext in the versions the bot uses. The image is pulled and removed like every other ncmake image, see [[How ncmake understands your app]].
