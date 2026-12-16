# AI assistant

ncmake ships two skills for AI coding assistants. [`skills/ncmake/`](https://github.com/ernolf/ncmake/tree/main/skills/ncmake) teaches how the Makefile works. [`skills/agent-skill-creator/`](https://github.com/ernolf/ncmake/tree/main/skills/agent-skill-creator) builds skills for your own app (see [below](#-skills-for-your-own-app)). Neither is needed for anything else: no build or release target reads them.

## 📥 Installing it

In any ncmake app:

```sh
make skill-install
```

It fetches every skill of the ncmake repository from the same `NCMAKE_REF` as the Makefile, so an app pinned to a tag gets the skills that describe that tag. Each goes with all its files into `~/.agents/skills/<name>/`, where Codex, GitHub Copilot and Gemini CLI read it. Claude Code reads only `~/.claude/skills/`, so `~/.claude/skills/<name>/SKILL.md` gets a stub: the frontmatter of the skill, unchanged, and one sentence that sends Claude Code to the skill. That location is per machine and covers every ncmake app you work on.

`skill_root` picks another directory below which both go, on the command line or in `ncmake.mk`: `make skill-install skill_root=.` puts the skills into the app, to commit if your team wants them shared. The stub then names the skill relative to the root of the repository, so it holds on every checkout. `make help` shows whether the ncmake skill exists in `skill_root`.

> [!IMPORTANT]
> `skill_dir`, which an older ncmake read, stops `make skill-install` with a message: rename it to `skill_root` in `ncmake.mk` and give it the directory that receives `.agents/` and `.claude/`. A copy an older ncmake put into `~/.claude/skills/ncmake/` is taken over: its `references/` go, and its `SKILL.md` becomes the stub.

Without an ncmake app at hand, for example to let the assistant convert an app to ncmake, fetch a directory directly:

```sh
mkdir -p ~/.agents/skills
curl -fsSL https://codeload.github.com/ernolf/ncmake/tar.gz/main | tar -xz -C ~/.agents/skills --strip-components=2 ncmake-main/skills/ncmake
```

They are plain Markdown, `SKILL.md` with a short YAML front matter, so any assistant that reads project instructions can use them, whether or not it calls them skills.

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

The skills track `main` like the rest of ncmake, but unlike the cached Makefile they are copies, so they do not refresh themselves. `make skill-install` again, best right after `make self-update`, compares each file with the current one, replaces it when they differ and removes a file the ref no longer has. The installed directories belong to the target: a change made there is lost at the next run.

> [!TIP]
> If your assistant supports project instructions of its own (`CLAUDE.md`, `AGENTS.md` or similar), keep them for what is specific to your app and leave ncmake to the skill file. Duplicating target descriptions is how the two drift apart.

## 🧰 Skills for your own app

`agent-skill-creator` is a skill for writing the skills of your own app, modelled on the workflow of Anthropic's [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) and written anew for every agent that follows the [Agent Skills specification](https://agentskills.io/specification). Ask the assistant for a skill, or to turn your agent files into skills, and it:

- lists the `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and Copilot instructions of the repository and the documents they link, and proposes a split: one repository skill whose description covers all work in the repository, which makes `AGENTS.md` unnecessary, and task skills or reference files for the rest. A linked document is only a request to the agent; a skill loads the right file when the task needs it;
- lays each skill out in `.agents/skills/<name>/` with a stub in `.claude/skills/<name>/SKILL.md`, the same layout `make skill-install` uses, and says why;
- writes the frontmatter and a description that makes agents load the skill when they should, and checks the result with `make lint-agents` ([[Lint]]); `make workflows-install W=lint-agents` adds the same check to the pull requests;
- tests the skill in a loop: realistic test prompts run with and without it, assertions graded, a benchmark of pass rate, time and tokens, your review, the next iteration; then it tunes the description against requests that should and should not load it.

Where Anthropic's skill-creator is installed, it uses its scripts for the benchmark, the review page in the browser and the description loop; without them every step runs by hand. A skill can be in any language, but international apps keep their development files in English as a rule, and a skill in another language reaches fewer contributors.
