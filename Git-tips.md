# 🛠️ Git tips

The ncmake workflow runs on short-lived branches: one branch per fix or feature, a pull request, a merge, back to `main`. That cycle repeats a handful of git commands over and over. This page collects shortcuts for them. None of it is part of ncmake; it is plain git configuration that makes the daily round trip shorter and catches the slips that are easy to make in it.

> [!TIP]
> **TL;DR** — `git config --global alias.<name> '<command>'` defines a shortcut. [`git swc`](#-creating-a-branch-safely) creates a branch and switches to it, but asks before it starts anywhere but `main`, the guarded [`git puh`](#-pushing-the-current-branch-safely) pushes the current branch for the first time, [`git resync`](#-updating-an-out-of-date-pull-request) rebases the branch of a pull request onto the newest `main` and pushes it, [`git merged`](#-cleaning-up-after-the-merge) brings you back to an up-to-date `main` and deletes the branch you were on, [`git gone`](#-removing-branches-that-are-gone-on-github) deletes every local branch that is gone on GitHub, and [`git pullall`](#-bringing-every-branch-up-to-date) fast-forwards every local branch that is behind its upstream, without switching.

- [Helpful aliases](#-helpful-aliases)
  - [Defining and listing aliases](#-defining-and-listing-aliases)
  - [Short forms](#-short-forms)
  - [Creating a branch safely](#-creating-a-branch-safely)
  - [Pushing the current branch safely](#-pushing-the-current-branch-safely)
  - [Updating an out-of-date pull request](#-updating-an-out-of-date-pull-request)
  - [Cleaning up after the merge](#-cleaning-up-after-the-merge)
  - [Removing branches that are gone on GitHub](#-removing-branches-that-are-gone-on-github)
  - [Bringing every branch up to date](#-bringing-every-branch-up-to-date)
- [Settings worth having](#-settings-worth-having)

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
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.sw switch
git config --global alias.unstage 'reset HEAD --'
git config --global alias.amend 'commit -a --amend --no-edit'
git config --global alias.st 'status -sb'
git config --global alias.lg 'log --oneline --graph --decorate -20'
git config --global alias.last 'log -1 HEAD'
```

| Alias | Stands for | Example |
| --- | --- | --- |
| `git ci` | `git commit` | `git ci -sm "fix(build): …"` |
| `git p` | `git push` | `git p` |
| `git pf` | `git push ‑‑force‑with‑lease` | after an amend or a rebase of your own branch |
| `git pu` | `git push ‑u origin` | `git pu my-branch` |
| `git co` | `git checkout` | `git co CHANGELOG.md` |
| `git br` | `git branch` | `git br -vv` |
| `git sw` | `git switch` | `git sw main` |
| `git unstage` | `git reset HEAD ‑‑` | `git unstage a.txt` takes the file out of the index again, its changes stay |
| `git amend` | `git commit ‑a ‑‑amend ‑‑no‑edit` | folds every change to a tracked file into the last commit, as [`make changelog`](Releasing) suggests for the release commit |
| `git st` | `git status ‑sb` | short status, with the branch and its distance to origin in the first line |
| `git lg` | `git log ‑‑oneline ‑‑graph ‑‑decorate ‑20` | the last 20 commits as a graph with branch and tag names |
| `git last` | `git log ‑1 HEAD` | the last commit with its message |

`--force-with-lease` overwrites the remote branch only if it still points where your last fetch saw it, so a force push cannot silently discard commits someone else added in the meantime.

`-a` in `git amend` saves the `git add` for the usual amend, a correction to files the commit already has. After a `git add -A` it changes nothing. A new file still needs `git add`, so it never slips into the commit unnoticed. The price: a change to a tracked file that is not meant for this commit goes in as well, so look at `git st` first.

### 🌱 Creating a branch safely

**Instead of:**

```sh
git switch -c my-branch
```

**just type:**

```sh
git swc my-branch
```

or `git swc` alone, which asks for the name.

**Set it up:**

```sh
git config --global alias.swc '!f() { b=$1; if [ -z "$b" ]; then [ -t 0 ] || { echo "no terminal to ask on" >&2; return 1; }; printf "new branch: "; read -r b; [ -n "$b" ] || { echo "no branch name given" >&2; return 1; }; else shift; fi; cur=$(git symbolic-ref --short -q HEAD) || cur="a detached HEAD"; if [ -z "$*" ] && [ "$cur" != main ] && [ "$cur" != master ]; then [ -t 0 ] || { echo "on $cur, not main; name the start point: git swc $b main" >&2; return 1; }; printf "on %s, not main: create %s from here? [y/N] " "$cur" "$b"; read -r a; case "$a" in [yY]) ;; *) return 1;; esac; fi; git switch -c "$b" "$@"; }; f'
```

**What it guards against.** A new branch starts on whatever is checked out. Created on the branch of a pull request that was squash merged in the meantime, it still carries that branch's commit under its old hash, and its own pull request shows it as a second commit. So on any branch but `main` or `master`, `git swc` asks first:

```text
on my-old-branch, not main: create my-branch from here? [y/N]
```

Anything but `y` stops before git is called. A start point after the name is taken as meant and asks nothing: `git swc my-branch main`. Without a terminal it stops and names that form, and without a name or with an empty answer it stops as well.

### 🛡️ Pushing the current branch safely

**Instead of** typing the branch name for its first push:

```sh
git push -u origin my-branch
```

**just type:**

```sh
git puh
```

It pushes the branch you are on, under its own name, after asking you once. Where the push is already decided, `git puh -y` (or `--yes`) skips the question. The flag follows the alias; `git -y puh` is refused by git itself.

**Set it up:**

```sh
git config --global alias.puh '!f() { b=$(git symbolic-ref --short -q HEAD) || { echo "detached HEAD, no branch" >&2; exit 1; }; case "$b" in main|master) echo "on $b, create the branch first" >&2; exit 1;; esac; git fetch -q --prune origin || exit; case "$(LC_ALL=C git for-each-ref --format="%(upstream:track)" "refs/heads/$b")" in *gone*) echo "origin no longer has $b, it was merged or deleted there: git merged cleans up" >&2; exit 1;; esac; case "${1-}" in -y|--yes) git push -u origin "$b"; exit;; "") ;; *) echo "usage: git puh [-y|--yes]" >&2; exit 2;; esac; [ -t 0 ] || { echo "no terminal to ask on" >&2; exit 1; }; printf "push %s to origin? [y/n] " "$b"; s=$(stty -g); trap "stty $s" EXIT; trap "exit 130" INT; stty -icanon -echo min 1 time 0; while a=$(dd bs=1 count=1 2>/dev/null); do case "$a" in [yY]) echo "$a"; stty "$s"; git push -u origin "$b"; exit;; [nN]) echo "$a"; exit 1;; esac; done; }; f'
```

**What it guards against.** `git pu HEAD` would also push the current branch without typing its name, but it pushes whatever you are on. If you forgot to create the branch, it pushes `main` straight to `origin/main`; if a typo created the branch under a different name, nothing shows it. `git puh`

1. stops when no branch is checked out (detached HEAD),
2. stops on `main` or `master`, so a forgotten `git switch -c` cannot reach the default branch,
3. stops when origin no longer has a branch it was pushed to before. After a merge GitHub deletes the branch, and a push of the local one that is still there would bring the merged branch back; `git merged` is what was meant. A fetch tells git that the branch is gone, so every `git puh` costs one round trip to origin first, and a failed fetch stops it,
4. stops when there is no terminal to ask on, instead of waiting for an answer that cannot come; `-y` needs none,
5. shows the name of the branch and pushes it with `-u origin` only after you press `y`. That prompt is where a misspelt branch name becomes visible.

The answer is a single key, no Enter: `y` or `Y` pushes, `n` or `N` cancels, and every other key, a stray Enter included, is ignored until one of the four comes. The alias reads the key with `stty` and `dd` rather than `read -n 1`, because git runs an alias with `/bin/sh`, which is dash on Debian and Ubuntu, and `read -n` is bash only. The terminal settings are restored on every way out, Ctrl-C included.

The push is its only step that changes anything, so after a failed push, a network timeout for example, `git puh` is simply run again.

### 🔁 Updating an out-of-date pull request

**Instead of** the three steps that bring the branch of a pull request up to date with `main`, as a repository may require before the merge:

```sh
git fetch origin
git rebase origin/main
git push --force-with-lease
```

**just type**, on the branch of the pull request:

```sh
git resync
```

The branch is rebased onto the newest `main` of origin and pushed. GitHub's **Update with rebase** button does the same on the server, but the commits it writes there carry no signature. `git resync` rebases on your machine, where `commit.gpgsign` signs them.

**Set it up:**

```sh
git config --global alias.resync '!f() { case "$#:${1-}" in 0:) base=main;; 2:to) base=$2;; *) base=;; esac; [ -n "$base" ] || { echo "usage: git resync [to <base>]" >&2; return 2; }; b=$(git symbolic-ref --short -q HEAD) || { echo "detached HEAD, no branch; a rebase that stopped ends with git rebase --continue or --abort" >&2; return 1; }; case "$b" in main|master|stable[0-9]*|"$base") echo "on $b, switch to the branch of the pull request" >&2; return 1;; esac; old=$(git rev-parse -q --verify "refs/remotes/origin/$b") || { echo "no origin/$b, push the branch first: git puh" >&2; return 1; }; r=; command -v retry >/dev/null 2>&1 && r=retry; refs=$($r git ls-remote origin "refs/heads/$base" "refs/heads/$b") || return 1; has=; cur=; set -- $refs; while [ $# -ge 2 ]; do case "$2" in "refs/heads/$base") has=1;; "refs/heads/$b") cur=$1;; esac; shift 2; done; [ -n "$has" ] || { echo "origin has no branch $base" >&2; return 1; }; [ -n "$cur" ] || { echo "origin no longer has $b, it was merged or deleted there: git merged cleans up" >&2; return 1; }; [ "$cur" = "$old" ] || { echo "$b on origin changed since your last fetch: git fetch origin and look at origin/$b; a git resync after that replaces it" >&2; return 1; }; $r git fetch origin "+refs/heads/$base:refs/remotes/origin/$base" || return 1; git rebase "refs/remotes/origin/$base" || { echo "git rebase stopped, nothing was pushed; once the rebase is done or aborted, run git resync again" >&2; return 1; }; $r git push --force-with-lease origin "$b"; }; f'
```

**Another base.** The branch of a pull request against a maintenance branch, `stable1.2` for example, is rebased onto that branch with `to <base>`:

```sh
git resync to stable1.2
```

> [!WARNING]
> Without `to`, `git resync` always rebases onto `main`; it does not ask GitHub which base the pull request has. On a branch made from `stable1.2` it moves the branch onto `main`, and the pull request against `stable1.2` then shows every commit of `main` as well.

**How it works.** `git resync`

1. stops when no branch is checked out (detached HEAD). A rebase that stopped leaves the HEAD detached until `git rebase --continue` or `--abort` ends it, so a `git resync` in the middle of one is refused,
2. stops on `main`, `master`, a `stable*` branch and on the base itself, where a rebase and a forced push are never meant,
3. stops when the branch was never pushed, as there is no pull request for it yet; `git puh` pushes it first,
4. reads the base and the branch on origin with one `git ls-remote`, the first access to the network. It stops when origin has no such base, after a typo for example; when origin no longer has the branch, because it was merged or deleted there (`git merged` cleans up); and when the branch on origin is not where your last fetch saw it, after a push from another machine or GitHub's **Update with rebase**. Nothing has changed yet at that point: `git fetch origin` brings in what is new, `git log origin/my-branch` shows it, and a `git resync` after that replaces it,
5. fetches the base alone into `origin/main`, or `origin/<base>`, with an explicit refspec. That works where the fetch refspec of origin is narrowed to some branches, and it leaves `origin/my-branch` where it was, which the push relies on,
6. replays the commits of the branch onto the base with `git rebase`. If the rebase stops, on a conflict or on uncommitted changes, nothing is pushed: once `git rebase --continue` or `--abort` ends it, `git resync` runs again,
7. pushes with `--force-with-lease`, which replaces the branch on origin only if it still is where `origin/my-branch` says, so a push from elsewhere since step 4 is refused as well.

A branch that is already up to date with the base stays as it is, and the push finds nothing to do.

When a command `retry` is on the `PATH`, one that repeats a failing command a few times, the three steps that use the network, `git ls-remote`, `git fetch` and `git push`, run through it; without one, each runs once. A missing base or a moved branch stops at once all the same, because `git ls-remote` succeeds in both cases and there is nothing to repeat. After any failure `git resync` is simply run again: until the push nothing on origin has changed, and a branch that is already rebased is pushed as it is.

### 🧹 Cleaning up after the merge

**Instead of** the round trip after every merged pull request:

```sh
git switch main && git pull && git branch -D my-branch
```

(or the same with `git checkout main` as the first step)

**just type**, while still on the merged branch:

```sh
git merged
```

You end up on an up-to-date `main`, and the branch is deleted. Its name is taken from where you stand, so nothing has to be typed.

**Set it up:**

```sh
git config --global alias.merged '!f() { base=main; b=; while [ $# -gt 0 ]; do case "$1" in into) [ -n "${2-}" ] || { echo "usage: git merged [<branch>] [into <base>]" >&2; return 1; }; base=$2; shift 2;; *) [ -z "$b" ] || { echo "usage: git merged [<branch>] [into <base>]" >&2; return 1; }; b=$1; shift;; esac; done; if [ -z "$b" ]; then b=$(git symbolic-ref --short -q HEAD) || { echo "detached HEAD, name the branch: git merged <branch>" >&2; return 1; }; fi; case "$b" in main|master|"$base") echo "on $b, name the merged branch: git merged <branch> [into <base>]" >&2; return 1;; esac; git rev-parse -q --verify "refs/heads/$b" >/dev/null || { echo "no local branch $b" >&2; return 1; }; if [ "$(git symbolic-ref --short -q HEAD)" = "$base" ]; then git pull --prune --ff-only || return 1; else old=$(git rev-parse -q --verify "refs/heads/$base"); if [ -n "$old" ]; then git fetch --prune origin && git fetch origin "$base:$base"; else git fetch --prune origin; fi && git switch "$base" || return 1; [ -z "$old" ] || [ "$old" = "$(git rev-parse HEAD)" ] || git --no-pager diff --stat "$old" HEAD; fi; git branch -D "$b"; }; f'
```

**How it works.** It fetches from origin with the refspecs configured for it, then fetches `main:main`, which fast-forwards the local `main` without leaving the branch. Then it switches to `main`, lists the files the merge changed with `git diff --stat`, as `git pull` would, and deletes the branch. The two fetches are separate because a refspec on the command line replaces the configured ones: the first, with `--prune`, drops the remote-tracking refs of branches that are gone on GitHub, and a branch kept out of the fetches, with `git config --add remote.origin.fetch '^refs/heads/<name>'` for example, stays out.

**Merged into another branch.** A pull request against a maintenance branch, `stable1.2` for example, is merged there, not into `main`. `into <base>` names that branch, and everything `git merged` does for `main` it then does for `<base>`:

```sh
git merged into stable1.2
git merged my-branch into stable1.2
```

If there is no local `<base>` yet, the switch creates it from `origin/<base>`.

Every step can fail on its own, a network timeout most of all, and the alias can simply be run again after any of them:

- If a fetch fails, you are still on the branch and no local branch has changed. Run `git merged` again.
- If `main` cannot be fast-forwarded because it has commits of its own, the second fetch refuses and you stay on the branch as well.
- If you already are on `main`, because a step after the switch failed or you switched yourself, name the branch: `git merged my-branch`. On `main` the alias pulls with `--ff-only` instead of fetching into it, then deletes the named branch.

Without a branch to delete, on `main` without an argument or on a detached HEAD, it stops and changes nothing.

It deletes with `-D`, without asking git whether the branch is merged, because a squash or rebase merge on GitHub creates new commits and `-d` would then refuse a branch that is in fact merged. Run it after the merge, not before: a branch that was pushed can still be restored from GitHub, but local commits that were never pushed are gone with it.

The same applies to the branches ncmake opens for you. After the pull request of `make version` is merged, `git merged` on `ncmake/release/x.y.z` leaves you on an up-to-date `main`, which is where [`make tag`](Releasing) runs. The remote side of the cleanup is a repository setting, see [[Deleting merged branches]].

### 🗑️ Removing branches that are gone on GitHub

**Instead of** hunting down old local branches whose pull requests were merged long ago, after a merge on another machine for example:

```sh
git fetch --prune
git branch -vv
git branch -D old-branch-1 old-branch-2 old-branch-3
```

(reading through the `git branch -vv` list for the branches marked `gone` and typing each name)

**just type:**

```sh
git gone
```

Every local branch that is gone on GitHub is deleted in one go.

**Set it up:**

```sh
git config --global alias.gone '!f() { git fetch --prune || return 1; cur=$(git symbolic-ref --short -q HEAD); LC_ALL=C git for-each-ref --format="%(if:equals=[gone])%(upstream:track)%(then)%(refname:short)%(end)" refs/heads | while read -r b; do [ -n "$b" ] || continue; if [ "$b" = "$cur" ]; then echo "skipping $b, it is checked out: git merged" >&2; else git branch -D "$b"; fi; done; }; f'
```

**How it works.** `git fetch --prune` drops the remote-tracking refs of branches deleted on GitHub. A local branch whose upstream ref has disappeared that way is marked as gone, and the alias deletes every such branch except the one checked out, for which it points to `git merged`.

- It only sees branches that have an upstream, that is, branches pushed with `-u` (as `git pu` and `git puh` do). A branch that was never pushed is never touched.
- The tracking state is read with `LC_ALL=C`. The `gone` that `git branch -vv` shows is translated, into `entfernt` in a German locale for example, so a filter on that output only works in English. `for-each-ref` under `LC_ALL=C` reports `[gone]` in every locale.
- If the fetch fails, nothing is deleted. If it stops between two deletions, running `git gone` again finds the remaining branches.

The same caution as for `git merged` applies: it deletes with `-D`, so run it when the pull requests of those branches are merged or closed.

### 🔄 Bringing every branch up to date

**Instead of** switching to every branch you keep locally, `main` and the maintenance branches for example, and pulling each:

```sh
git switch stable1.1 && git pull
git switch stable1.2 && git pull
git switch main && git pull
```

(each switch rewrites the files that differ between the branches, and a local change stops it)

**just type:**

```sh
git pullall
```

Every local branch that is behind its upstream is fast-forwarded, without a switch, and listed with the files that changed, as `git pull` lists them.

**Set it up:**

```sh
git config --global alias.pullall '!f() { [ $# -eq 0 ] || { echo "usage: git pullall" >&2; return 2; }; git fetch --all --prune || return 1; cur=$(git symbolic-ref -q HEAD); git for-each-ref --format="%(if)%(upstream)%(then)%(refname) %(upstream) %(refname:short) %(upstream:short) %(worktreepath)%(end)" refs/heads | while read -r ref up b ub wt; do [ -n "$ref" ] || continue; old=$(git rev-parse "$ref"); new=$(git rev-parse -q --verify "$up^{commit}") || { echo "skipping $b, its upstream $ub is gone: git gone" >&2; continue; }; git merge-base --is-ancestor "$new" "$old" && continue; git merge-base --is-ancestor "$old" "$new" || { echo "skipping $b, it has commits $ub lacks" >&2; continue; }; if [ "$ref" = "$cur" ]; then git merge -q --ff-only "$up" </dev/null || { echo "skipping $b, git merge stopped, see above" >&2; continue; }; elif [ -n "$wt" ]; then echo "skipping $b, it is checked out in $wt" >&2; continue; else git update-ref -m "pullall: fast-forward" "$ref" "$new" "$old" || continue; fi; echo "$b: $(git rev-parse --short "$old")..$(git rev-parse --short "$new")"; git --no-pager diff --stat "$old" "$new"; done; return 0; }; f'
```

**How it works.** One `git fetch --all --prune` fetches from every remote, the only access to the network. Then the alias goes through the local branches that have an upstream:

- A branch that is behind its upstream and has no commits of its own is fast-forwarded and shown with its old and new commit and `git diff --stat`. The branch you are on moves with `git merge --ff-only`, which updates the working tree as well. Every other branch moves with `git update-ref`, which leaves the working tree alone and moves the branch only if it still points where the alias read it.
- A branch that is up to date or ahead of its upstream, and a branch without an upstream, is passed over without a line.
- A branch is skipped with a line that names the reason when it has commits its upstream lacks (that takes a merge or a rebase, which the alias never does), when its upstream is gone on GitHub (`git gone` deletes it), when it is checked out in another worktree (run `git pullall` there), or when a local change stands in the way of the branch you are on (git names the files). The other branches move all the same.

It takes no arguments, and called with one it prints its usage and exits with status 2. Otherwise it fails only when the fetch fails, with exit status 1; a skipped branch is no failure. After a network timeout `git pullall` is simply run again, and the branches it already moved are passed over as up to date. A wrapper that repeats a command until it succeeds therefore repeats a failed fetch and nothing else.

## ⚙️ Settings worth having

Not every improvement needs an alias. A few settings change how the plain commands behave:

```sh
git config --global fetch.prune true
git config --global pull.ff only
git config --global push.autoSetupRemote true
```

| Setting | Effect |
| --- | --- |
| `fetch.prune true` | every fetch and pull drops the remote-tracking refs of branches deleted on GitHub, as if `‑‑prune` were given |
| `pull.ff only` | `git pull` only fast-forwards. If the local branch has commits of its own, it stops instead of creating a merge commit |
| `push.autoSetupRemote true` | the first `git push` of a new branch sets its upstream on its own, without `‑u`. It needs git 2.37 or newer; older versions ignore the setting silently |

`git merged`, `git gone` and `git pullall` pass `--prune` and `--ff-only` themselves, so they behave the same with or without these settings.

One more thing needs no configuration at all: `git switch -` returns to the branch you were on before, just like `cd -` does for directories.
