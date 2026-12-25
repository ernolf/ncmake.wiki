# 🔄 The workflow updater

The [[workflow manager|Workflows]] lets you install and update your CI workflows from their upstream templates by hand (`make workflows-update`). The **workflow updater** automates the update side: on a schedule it runs `make workflows-update` for you and opens a pull request whenever a managed workflow or the [[bootstrap stub|Getting started]] has changed upstream. It is what replaces Dependabot for the files under `.github/workflows/`.

> [!TIP]
> **TL;DR** — Install with `make workflows-install W=workflow-updater`, set up the [[GitHub App]] it authenticates with, and from then on you get a pull request whenever your managed workflows drift from upstream. Locally modified workflows are left untouched.

- [What it does](#-what-it-does)
- [Installing it](#-installing-it)
- [The GitHub App it needs](#-the-github-app-it-needs)
- [When it runs](#-when-it-runs)
- [What a run does](#-what-a-run-does)
- [The pull request it opens](#-the-pull-request-it-opens)
- [Rebasing its pull request](#-rebasing-its-pull-request)
- [Why not Dependabot](#-why-not-dependabot)

## 🔍 What it does

`workflow-updater.yml` is a workflow ncmake ships itself (source `ncmake`, like `release.yml`). Once installed and scheduled it:

1. brings the committed bootstrap stub to the one of ncmake `main`, see [below](#the-bootstrap-stub),
2. fetches the ncmake modules (`make dev-init`),
3. refreshes the managed workflows from their upstream templates and, off the `stable*` branches, adds the lint workflows that would find a file to check (`make workflows-update`),
4. opens a pull request if anything changed.

Besides the lint workflows it adds, it only ever touches workflows that are **managed** (listed in `.ncmake-workflows.json`) and **not locally modified**. Anything you edited by hand is left alone, exactly as with a manual `make workflows-update`.

### The bootstrap stub

A committed stub keeps working as it is, but a newer one can be better: the current one, for example, retries a failed first fetch. The updater holds the file `make` reads in your repository (`GNUmakefile`, `makefile` or `Makefile`) against [`bootstrap/GNUmakefile`](https://github.com/ernolf/ncmake/blob/main/bootstrap/GNUmakefile) of ncmake `main` and puts the newer stub into the same pull request.

- The `NCMAKE_REF` line stays as you have it, so a pinned version stays pinned.
- The file keeps its name. A stub still committed as `Makefile` is updated there; `git mv Makefile GNUmakefile` stays up to you.
- A full copy of the Makefile, a Makefile of your own and a stub with other lines added are left alone, and the log of the run says so.

## 🧩 Installing it

It is a normal ncmake-provided workflow, so it installs through the manager:

```sh
make workflows-install W=workflow-updater
git add .github/workflows/
```

Commit and merge that like any other workflow adoption. From then on `workflow-updater.yml` lives in `.github/workflows/` and is itself managed, so a later run keeps it up to date too.

## 🔑 The GitHub App it needs

The updater changes files under `.github/workflows/`, which the automatic `GITHUB_TOKEN` may not push, and its commit must be verified when your branch protection requires signed commits. A **GitHub App** covers both: its token pushes the workflow files, and the pull request is committed as the app's bot with a verified signature. It also triggers your CI checks (a real actor, unlike the `GITHUB_TOKEN`), so you see whether a template update breaks anything before you merge.

> [!IMPORTANT]
> Set the app up once, following **[[A GitHub App for the workflow updater|GitHub App]]**. It needs Contents, Pull requests and Workflows (each Read and write), installed on the repository, with its Client ID and private key stored as the `NCMAKE_UPDATER_CLIENT_ID` and `NCMAKE_UPDATER_PRIVATE_KEY` secrets. Without it the run fails the moment there is a workflow change to push.

## ⏰ When it runs

- **On a schedule:** daily at 05:30 UTC (the `cron` line in the workflow). GitHub runs scheduled workflows on a best-effort basis and [delays them under load](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule), so in practice the run starts a couple of hours after the cron time, not on the minute. That is expected, not a failure: it only needs to catch an upstream change within a day, so the delay does not matter here. A run with nothing to do is a quiet no-op, and standard runners are free on public repositories, so a daily check costs nothing.
- **On demand:** *Actions* tab → **ncmake workflow update** → **Run workflow** (`workflow_dispatch`).

The manual trigger only appears once the workflow is on your default branch. That is how `workflow_dispatch` works, and it is why installing the updater means merging it to `main` first. It stays idle until the schedule fires or you trigger it.

## ⚙️ What a run does

A first job picks the branches: the default branch and every `stable*` branch that carries `.github/workflows/.ncmake-workflows.json`. For each of them the update job mints the app token, checks the branch out, refreshes the stub, runs `make dev-init` then `make workflows-update`, and hands any resulting changes to the pull-request step. `ubuntu-latest` already carries make, git, curl and python3, so there is nothing to set up. The commit is signed by the app's bot (so it is verified) and carries a matching `Signed-off-by`, so the DCO check passes.

## 🚀 The pull request it opens

If anything changed, the updater opens a pull request titled **`ci: update managed CI workflows from upstream`** on the branch `ncmake/ci/workflow-update`, containing only the refreshed and added files under `.github/workflows/` (plus the updated lock), the text of a license an updated workflow names, and the stub. When only the stub changed, the title is **`ci: update the ncmake bootstrap stub from upstream`**. Review the diff and merge it like the original adoption.

**Maintenance lines.** On a `stable*` branch the pull request goes against the line, from `ncmake/ci/workflow-update-stableX.Y`. A line keeps the set of workflows of the tag it started from: the updater refreshes those, and a workflow `main` gained later comes over with `make workflows-install W=<name> PR=1` on the line, see [[Releasing]]. A line whose branch is deleted, as `make stable-branch RETIRE=1` offers, drops out by itself.

If nothing changed upstream, no pull request is opened and the run is quiet.

Once you merge that pull request, the updater's cleanup job deletes its branch right away, so it never leaves a stale branch behind between runs. This is the updater tidying up after *itself* — it is a different mechanism from the repository-wide [[Automatically delete head branches|Deleting merged branches]] setting, which removes the head branch of *every* merged pull request. Either one keeps this branch from piling up; enabling both is harmless, as the branch is simply already gone by the time the other would act.

## 💬 Rebasing its pull request

When a pull request of the updater has fallen behind its base, ask for a rebase by writing a comment on it:

```text
@ncmake-updater rebase
```

The updater reacts with 👀 as soon as it picks the comment up, and with 🚀 when it is through. Both reactions go through the default `github.token`, which needs `pull-requests: write` for a comment on a pull request; the workflow asks for it. What happens in between is not a rebase in the git sense: the update job runs again against the current base of that pull request, the default branch or the line, regenerates the workflows there and lets `create-pull-request` rebuild the branch from that base, which gets you to the same place.

> [!IMPORTANT]
> Use the comment instead of GitHub's **Update with rebase** button. That button, like a `git rebase` in the runner, pushes commits that no key has signed, so the pull request loses its verified status and a branch protection that requires signed commits blocks the merge. The command goes through the API, where the app signs again, so every commit stays verified.

Who may ask is what is checked: only a comment whose author association is `OWNER`, `MEMBER` or `COLLABORATOR` starts a run, so a passer-by cannot make the branch be rebuilt. The command counts only on a pull request of the updater, `ncmake/ci/workflow-update` or `ncmake/ci/workflow-update-stableX.Y` of this repository; on any other pull request and on plain issues the updater leaves it alone, so another workflow that opens pull requests through the same app can answer it on its own pull request, as the [backport workflow](https://github.com/ernolf/ncmake/wiki/Backport#-rebasing-a-backport-pull-request) does.

The command is listed in the pull-request body as well, so it is at hand where you need it.

## 🤝 Why not Dependabot

Dependabot's `github-actions` ecosystem and this updater both change the same files, so running both makes them fight: each edit flags the workflows as locally modified for the other. The upstream templates already keep their action pins current, and `make workflows-update` brings those along, so the updater is the single source of truth. Keep the `github-actions` ecosystem in `dependabot.yml` away from `.github/workflows/` and let the updater own that folder; point it at `directory: "/.ncmake/workflows"` when the app has [workflows of its own](https://github.com/ernolf/ncmake/wiki/Workflows#-workflows-of-your-own), and keep npm and Composer under Dependabot.
