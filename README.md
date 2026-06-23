# article-header-prompt

A [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) **Skill** that turns an article draft (memo, essay, newsletter, blog post) into a polished, copy-paste-ready **image-generation prompt** for an article header.

It only writes the creative brief and the prompt. It does **not** generate the image, call any image API, or write code.

## What it produces

- A **Header Image Brief** (thesis, target reader, tone, visual metaphor, composition, palette, things to avoid)
- A single **copy-paste prompt** you paste into any image generator
- A **negative prompt** and **recommended settings** (5:2 header ratio)
- Up to 2 alternate directions when meaningfully different

## Install

This repo holds the skill in a `article-header-prompt/` folder. Installing means copying that folder into your Claude Code skills directory.

### Option A — let the AI install it

Open Claude Code and say:

> Install this skill into `~/.claude/skills`: https://github.com/nukk-pain/article-header-prompt

The assistant will clone the repo and copy the `article-header-prompt/` folder to the right place.

### Option B — install manually

User-level (available in every project):

```bash
git clone https://github.com/nukk-pain/article-header-prompt /tmp/ahp
mkdir -p ~/.claude/skills
cp -R /tmp/ahp/article-header-prompt ~/.claude/skills/
rm -rf /tmp/ahp
```

Project-level (only inside one project) — replace `~/.claude` with `<project>/.claude`:

```bash
cp -R /tmp/ahp/article-header-prompt <project>/.claude/skills/
```

After install, the skill lives at `~/.claude/skills/article-header-prompt/SKILL.md` and Claude Code picks it up automatically.

## Use

In Claude Code, either invoke it directly:

```
/article-header-prompt
```

…or just describe the task and the skill triggers itself:

> Turn this draft into a header image prompt: <paste your article>

## Repo layout

```
article-header-prompt/      <- this folder is the installable skill
  SKILL.md
README.md
LICENSE
```

## License

MIT
