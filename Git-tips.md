# 🛠️ Git tips

The ncmake workflow runs on short-lived branches: one branch per fix or feature, a pull request, a merge, back to `main`. That cycle repeats a handful of git commands over and over. This page collects shortcuts for them. None of it is part of ncmake; it is plain git configuration that makes the daily round trip shorter and catches the slips that are easy to make in it.

> [!TIP]
> **TL;DR** — `git config --global alias.<name> '<command>'` defines a shortcut. The guarded [`git puh`](#-pushing-the-current-branch-safely) pushes the current branch for the first time, and [`git merged`](#-cleaning-up-after-the-merge) brings you back to an up-to-date `main` and deletes the branch you were on.

- [Helpful aliases](#-helpful-aliases)
  - [Defining and listing aliases](#-defining-and-listing-aliases)
  - [Short forms](#-short-forms)
  - [Pushing the current branch safely](#-pushing-the-current-branch-safely)
  - [Cleaning up after the merge](#-cleaning-up-after-the-merge)

## 🔤 Helpful aliases

Git has no built-in abbreviations: `git ci` only works where someone has defined it. An alias is one line of configuration, and with `--global` it holds for every repository of the user who sets it. On a machine where you work as a different user than usual, `root` for example, the aliases have to be defined for that user as well.

### 📋 Defining and listing aliases

```sh
git config --global alias.<name> '<command>'
```

The command is everything that would follow `git`, and further arguments are appended when you call the alias. A command that starts with `!` is run by the shell instead, which allows several commands and checks in one alias.

To list the aliases that are defined, an alias is the shortest way as well:

```sh
git config --global alias.alias 'config --get-regexp ^alias[.]'
```

`git alias` then prints every alias with its command. `[.]` matches a literal dot just like `\.` does, but needs no escaping through the shell and the git configuration file. To see in which file each alias is defined, run `git config --show-origin --get-regexp '^alias[.]'`.

### ✂️ Short forms

```sh
git config --global alias.ci commit
git config --global alias.p push
git config --global alias.pf 'push --force-with-lease'
git config --global alias.pu 'push -u origin'
```

| Alias | Stands for | Example |
| --- | --- | --- |
| `git ci` | `git commit` | `git ci -sm "fix(build): …"` |
| `git p` | `git push` | `git p` |
| `git pf` | `git push --force-with-lease` | after an amend or a rebase of your own branch |
| `git pu` | `git push -u origin` | `git pu my-branch` |

`--force-with-lease` overwrites the remote branch only if it still points where your last fetch saw it, so a force push cannot silently discard commits someone else added in the meantime.

### 🛡️ Pushing the current branch safely

`git pu HEAD` would push whatever branch you are on, under its own name, without typing it. That is exactly the risk: if you forgot to create the branch, or a typo created it under a different name than intended, nothing stops the push. On `main` it would even push straight to `origin/main`. A guarded alias checks first:

```sh
git config --global alias.puh '!b=$(git symbolic-ref --short -q HEAD) || { echo "detached HEAD, no branch" >&2; exit 1; }; case "$b" in main|master) echo "on $b, create the branch first" >&2; exit 1;; esac; printf "push %s to origin? [y/N] " "$b"; read a; [ "$a" = y ] && git push -u origin "$b"'
```

`git puh`

1. stops when no branch is checked out (detached HEAD),
2. stops on `main` or `master`, so a forgotten `git switch -c` cannot reach the default branch,
3. shows the name of the branch and pushes it with `-u origin` only after you answer `y`. That prompt is where a misspelt branch name becomes visible.

The push is its only step that changes anything, so after a failed push, a network timeout for example, `git puh` is simply run again.

### 🧹 Cleaning up after the merge

Once the pull request is merged, the local round trip is always the same: bring `main` up to date, switch to it, delete the branch. An alias that takes the branch name from where you stand needs nothing typed:

```sh
git config --global alias.merged '!f() { b=$1; if [ -z "$b" ]; then b=$(git symbolic-ref --short -q HEAD) || { echo "detached HEAD, name the branch: git merged <branch>" >&2; return 1; }; fi; case "$b" in main|master) echo "on $b, name the merged branch: git merged <branch>" >&2; return 1;; esac; git rev-parse -q --verify "refs/heads/$b" >/dev/null || { echo "no local branch $b" >&2; return 1; }; if [ "$(git symbolic-ref --short -q HEAD)" = main ]; then git pull --prune --ff-only || return 1; else git fetch --prune origin main:main && git switch main || return 1; fi; git branch -D "$b"; }; f'
```

Run `git merged` while still on the merged branch. It fetches and fast-forwards the local `main` without leaving the branch, then switches to `main` and deletes the branch. `--prune` also drops the remote-tracking refs of branches that are gone on GitHub.

Every step can fail on its own, a network timeout most of all, and the alias can simply be run again after any of them:

- If the fetch fails, you are still on the branch and nothing has changed. Run `git merged` again.
- If `main` cannot be fast-forwarded because it has commits of its own, the fetch refuses and you stay on the branch as well.
- If you already are on `main`, because a step after the switch failed or you switched yourself, name the branch: `git merged <branch>`. On `main` the alias pulls with `--ff-only` instead of fetching into it, then deletes the named branch.

Without a branch to delete, on `main` without an argument or on a detached HEAD, it stops and changes nothing.

It deletes with `-D`, without asking git whether the branch is merged, because a squash or rebase merge on GitHub creates new commits and `-d` would then refuse a branch that is in fact merged. Run it after the merge, not before: a branch that was pushed can still be restored from GitHub, but local commits that were never pushed are gone with it.

The same applies to the branches ncmake opens for you. After the pull request of `make version` is merged, `git merged` on `ncmake/release/x.y.z` leaves you on an up-to-date `main`, which is where [`make tag`](Releasing) runs. The remote side of the cleanup is a repository setting, see [[Deleting merged branches]].
