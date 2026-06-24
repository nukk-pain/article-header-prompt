# Agent install runbook — article-header-prompt

You are an AI coding agent installing this skill for a user. Follow these steps.

## 0. What this is

A Claude Code Skill. The installable unit is the `article-header-prompt/` folder in this
repo (the one containing `SKILL.md`). "Installing" means placing that folder under a Claude
Code skills directory so the harness auto-loads it.

## 1. Prerequisites

- The user runs Claude Code (or a compatible harness that reads `<root>/.claude/skills/`).
- `git` available, or the ability to download the repo contents another way.

## 2. Get the code

```bash
git clone https://github.com/nukk-pain/article-header-prompt /tmp/ahp
```

If `git` is unavailable, download the repo tarball and extract it to `/tmp/ahp` instead.

## 3. Decide install scope

Pick based on what the user asked:

- **User-wide** (default — available in every project): target `~/.claude/skills`.
- **Project-only** (the user named a specific project, or wants it scoped there): target
  `<project>/.claude/skills`, where `<project>` is that repo's root.

If unsure, default to user-wide.

## 4. Install

Replace `<TARGET>` with the directory chosen in step 3.

```bash
mkdir -p <TARGET>
cp -R /tmp/ahp/article-header-prompt <TARGET>/
rm -rf /tmp/ahp
```

Copy **only** the inner `article-header-prompt/` folder — not the repo root. The result must be:

```
<TARGET>/article-header-prompt/SKILL.md
```

## 5. Verify

- Confirm `<TARGET>/article-header-prompt/SKILL.md` exists.
- In a fresh Claude Code session, the skill `article-header-prompt` should appear in the
  available-skills list. Invoking `/article-header-prompt` should load it.

## 6. Usage (tell the user)

Two ways to use it:

- Invoke directly: `/article-header-prompt`
- Or just describe the task and it self-triggers, e.g.:
  > Turn this draft into a header image prompt: <paste your article>

It returns a Header Image Brief, one copy-paste image prompt, a negative prompt, recommended
settings (5:2 header ratio), and up to two alternate directions. Paste the prompt into any
image generator — the skill does not generate the image itself.
