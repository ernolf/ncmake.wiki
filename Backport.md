# 🍒 The backport command

A fix merged into `main` usually has to reach the [maintenance lines](https://github.com/ernolf/ncmake/wiki/Releasing#maintenance-lines) too. By hand that is a cherry-pick, a branch, a push and a pull request per fix and per line, and a cherry-pick committed in a terminal or a runner without your key is not verified. The **backport workflow** does it from a comment on the pull request.

> [!TIP]
> **TL;DR:** Install with `make workflows-install W=backport`, with the [[GitHub App]] of the workflow updater set up. Then write `/backport to stable0.7` as a comment on a pull request, and once it is merged a verified, signed-off pull request against `stable0.7` opens for you.

- [Installing it](#-installing-it)
- [The command](#-the-command)
- [The backport pull request](#-the-backport-pull-request)
- [When it cannot backport](#-when-it-cannot-backport)
- [Reactions](#-reactions)
- [Why the merge trigger is push](#-why-the-merge-trigger-is-push)

## 🧩 Installing it

`backport.yml` is a template of the `ncmake` source, so it installs through the [[workflow manager|Workflows]]:

```sh
make workflows-install W=backport
git add .github/workflows/
```

Merge it to the default branch. A comment always runs the copy there. The merge runs the copy on the branch the pull request was merged into, so a command that waits on an open pull request against a `stable*` branch runs only if that line has the workflow too; without it, write the command once the pull request is merged.

It authenticates with the same [[GitHub App]] as the [[workflow updater|Workflow updater]], through the `NCMAKE_UPDATER_CLIENT_ID` and `NCMAKE_UPDATER_PRIVATE_KEY` secrets. The app token is what makes the backport commit verified, what lets it carry a change to a workflow file, and what makes the backport pull request run your CI checks.

## 💬 The command

Write it as a comment on the pull request, on a line of its own:

```text
/backport to stable0.7
```

This is the syntax of the Nextcloud backport bot, so it is familiar to anyone who works on Nextcloud apps. One line per branch backports to several lines at once:

```text
/backport to stable0.7
/backport to stable0.6
```

- **On a merged pull request** the backport runs right away.
- **On an open pull request** the command waits for the merge. The merge reads every comment of the pull request again and runs each command it finds. When several comments name the same branch, the newest one counts.
- **Who may ask:** only a comment whose author association is `OWNER`, `MEMBER` or `COLLABORATOR`. Anyone else gets an answer saying so, and nothing runs.

## 🚀 The backport pull request

- **Content:** the commits of the pull request, cherry-picked onto the target branch. They come from `refs/pull/<number>/head`, so they are the original commits whichever way the pull request was merged; merge commits inside it are left out, as the Nextcloud bot does.
- **One commit:** the cherry-pick runs with `--no-commit`, and `create-pull-request` commits the result through the API. The commit is signed by the app's bot, so it is **Verified**, and carries its `Signed-off-by`, so **DCO** passes.
- **Commit message:** the title of the backport, then the message of every original commit, sign-offs included, each followed by the `(cherry picked from commit …)` line `git cherry-pick -x` adds.
- **Branch:** `ncmake/backport/<number>/<target branch>`, for example `ncmake/backport/42/stable0.7`.
- **Title:** the original title with the target branch appended, `fix: keep the label [stable0.7]`.
- **Body:** a link to the original pull request and the list of commits.
- **Labels:** every label of the original pull request, plus `backport`. A repository without the label `backport` gets it created on the first backport.
- **Assignee:** the assignees of the original pull request; when it has none, the author of the `/backport to …` comment.

Review and merge it like any other pull request against the line. Its branch goes away after the merge through [[Automatically delete head branches|Deleting merged branches]] or the `branch-cleanup` workflow.

## 🧱 When it cannot backport

The job never leaves a half-done branch behind. Instead it answers on the original pull request:

| Case | Answer |
|---|---|
| the change conflicts with the target branch | the conflicting files and the commands for a manual backport |
| the target branch does not exist | the name it did not find |
| the commenter may not ask | who may |
| the command is not understood | the syntax |
| the change is already on the target branch | that there is nothing to backport |
| the pull request was closed without a merge | that there is nothing to backport |

The manual backport for a conflict is the flow from [Releasing](https://github.com/ernolf/ncmake/wiki/Releasing#maintenance-lines): fetch the branch and the pull request, cherry-pick with `-x`, resolve, push and open the pull request yourself.

## 😀 Reactions

The comment with the command shows how far it got:

| Reaction | Meaning |
|---|---|
| 👀 | picked up; on an open pull request it now waits for the merge |
| 🚀 | the backport pull request is open |
| 👎 | the backport failed, the answer says why |
| 😕 | the command was not understood |

## 🔐 Why the merge trigger is push

A merge starts the backport through the push of its merge commit to the default branch or a `stable*` branch.

- **Secrets also for a fork:** a push runs with the repository's secrets also when the pull request came from a fork, so the app token can be minted for an outside contribution. A `pull_request` workflow runs without them. `pull_request_target`, which ran with them before, is [blocked by default](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) in public repositories since December 2026.
- **Which pull request:** the job asks the API which merged pull request has the pushed commit as its merge commit and the pushed branch as its base. A squash, a merge and a rebase all leave that commit at the head of the branch.
- **No backport:** for a push without such a pull request, the push of a new branch, a force push and a deleted branch.
