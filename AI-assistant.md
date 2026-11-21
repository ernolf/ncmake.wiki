# AI assistant

ncmake ships a skill that teaches an AI coding assistant how the Makefile works. It lives in [`skills/ncmake/`](https://github.com/ernolf/ncmake/tree/main/skills/ncmake) in the repository and is not needed for anything else: no build or release target reads it, and an app repository never contains it.

## 📥 Installing it

In any ncmake app:

```sh
make skill-install
```

It fetches `SKILL.md` and `references/` from the same `NCMAKE_REF` as the Makefile, so an app pinned to a tag gets the skill that describes that tag, and puts them into `~/.claude/skills/ncmake/`. That location is per machine and covers every ncmake app you work on. `skill_dir` picks another one, on the command line or in `ncmake.mk`: `make skill-install skill_dir=.claude/skills/ncmake` scopes the skill to a single app; keep it out of the commit, or commit it if your team wants it shared. `make help` shows whether a copy exists in `skill_dir`.

Without an ncmake app at hand, for example to let the assistant convert an app to ncmake, fetch the directory directly:

```sh
mkdir -p ~/.claude/skills
curl -fsSL https://codeload.github.com/ernolf/ncmake/tar.gz/main | tar -xz -C ~/.claude/skills --strip-components=2 ncmake-main/skills/ncmake
```

It is plain Markdown, `SKILL.md` with a short YAML front matter, so any assistant that reads project instructions can use it, whether or not it calls them skills.

## 📚 What it contains

The skill is written against the live Makefile, not against this wiki. `SKILL.md` holds what every task needs; the detail of each module is in a file of `references/`, which the assistant reads only when the task needs it, so the skill costs little context until then. That split follows the progressive disclosure that Anthropic's [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) recommends.

- how to recognise an ncmake app, and that the stub belongs in the repository root as `GNUmakefile`
- the path for a newcomer: adding ncmake to an app, what the host needs, the first steps in order, the commit subjects the changelog uses, the command-line switches and every `ncmake.mk` setting
- the ground rules an assistant otherwise gets wrong, starting with `make build`, which already runs `composer install --no-dev` and the frontend install and build
- a lookup table from job to target
- the four container images, `PHP=min|max` and `RUNTIME=`
- the keep model and what `check-build` does
- the release order, the developer modules, the App Store module, the workflow manager and the updater
- the four analysers: `bundle-report` and `build-audit` on the bundle, `consistency-audit` and `build-verify` on the checkout, and that none of them writes into the app
- the workflows ncmake ships, the app's own in `.ncmake/workflows/`, and the one line in `ncmake.mk` that adds a workflow source
- fourteen failure messages with cause and remedy

## 🔒 What it does not let an assistant do

One rule in the file separates the targets that only read from the ones that commit, tag, push, sign or write to the App Store. Reading targets are fair game on the assistant's own initiative; everything else runs only when you say so, one step per request. That is the reason to hand the assistant this file rather than let it guess: a wrong guess at `make tag` or `make publish` is public.

## 🔄 Keeping it current

The skill tracks `main` like the rest of ncmake, but unlike the cached Makefile it is a copy, so it does not refresh itself. `make skill-install` again, best right after `make self-update`, compares each file with the current one, replaces it when they differ and removes a reference file the ref no longer has.

> [!TIP]
> If your assistant supports project instructions of its own (`CLAUDE.md`, `AGENTS.md` or similar), keep them for what is specific to your app and leave ncmake to the skill file. Duplicating target descriptions is how the two drift apart.
