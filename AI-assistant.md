# AI assistant

ncmake ships a skill file that teaches an AI coding assistant how the Makefile works. It lives at [`skills/ncmake/SKILL.md`](https://github.com/ernolf/ncmake/blob/main/skills/ncmake/SKILL.md) in the repository and is not needed for anything else: nothing in `make` reads it, and an app repository never contains it.

## 📥 Installing it

Copy the file to where your assistant looks for skills:

```sh
mkdir -p ~/.claude/skills/ncmake
curl -fsSL https://raw.githubusercontent.com/ernolf/ncmake/main/skills/ncmake/SKILL.md -o ~/.claude/skills/ncmake/SKILL.md
```

That location is per machine and covers every ncmake app you work on. To scope it to a single app instead, put the same file in `.claude/skills/ncmake/SKILL.md` inside that repository and keep it out of the commit, or commit it if your team wants it shared.

It is plain Markdown with a short YAML front matter, so any assistant that reads project instructions can use it, whether or not it calls them skills.

## 📚 What it contains

The skill file is written against the live Makefile, not against this wiki:

- how to recognise an ncmake app, and that the `Makefile` belongs in the repository root
- the ground rules an assistant otherwise gets wrong, starting with `make build`, which already runs `composer install --no-dev` and `npm ci && npm run build`
- a lookup table from job to target
- the four container images, `PHP=min|max` and `RUNTIME=`
- the keep model and what `check-build` does
- the release order, the developer modules, the App Store module, the workflow manager and the updater
- the four analysers: `bundle-report` and `build-audit` on the bundle, `consistency-audit` and `build-verify` on the checkout, and that none of them writes into the app
- the workflows ncmake ships, and the three-line contract that adds a workflow source in `ncmake.mk`
- fourteen failure messages with cause and remedy

## 🔒 What it does not let an assistant do

One rule in the file separates the targets that only read from the ones that commit, tag, push, sign or write to the App Store. Reading targets are fair game on the assistant's own initiative; everything else runs only when you say so, one step per request. That is the reason to hand the assistant this file rather than let it guess: a wrong guess at `make tag` or `make publish` is public.

## 🔄 Keeping it current

The file tracks `main` like the rest of ncmake, but unlike the cached Makefile it is a copy you made, so it does not refresh itself. Running the `curl` line again overwrites it with the current version.

> [!TIP]
> If your assistant supports project instructions of its own (`CLAUDE.md`, `AGENTS.md` or similar), keep them for what is specific to your app and leave ncmake to the skill file. Duplicating target descriptions is how the two drift apart.
