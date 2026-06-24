---
name: article-header-prompt
description: Use this skill when the user wants to turn an article draft, memo, essay, newsletter, or blog post into a polished image-generation prompt for an article header. The skill only creates the creative brief and copy-paste-ready prompt. It does not call image generation tools or APIs.
---

# Article Header Prompt

Convert an article draft into high-quality header image prompts that the user can copy into an external image generator.

Do not generate the image. Do not call image tools. The deliverable is **three prompt files written to disk**, one per visual direction.

## Workflow

1. Read the draft fully.
2. Infer the editorial intent:
   - core thesis
   - target reader
   - emotional tone
   - domain context
   - visual metaphor
   - concrete subjects or scene candidates
   - cliches to avoid
3. Choose **three meaningfully different** visual directions (not minor variations of one idea).
4. For each direction, produce a complete prompt package: brief table, copy-paste-ready prompt, negative prompt, and recommended settings.
5. Write each package to its own numbered file under the output folder (see **File Output**).
6. After writing, reply in chat with the output folder path and a one-line summary of each direction.

## Visual Direction Rules

Prefer concrete, inspectable imagery over abstract decoration.

Good directions:
- editorial photography
- cinematic realistic scene
- clean object-focused studio shot
- conceptual 3D render
- restrained technical illustration
- minimal symbolic object

Avoid default cliches unless the article specifically requires them:
- humanoid robot
- glowing brain
- robot hand touching human hand
- purple gradient
- floating network lines
- generic cloud icons
- random circuit-board background
- text inside the image
- fake UI screenshots
- vague "futuristic city"

## File Output

Write the result to disk. Do not paste the full prompts into chat — only summarize.

**Folder:** create `output/YYYYMMDD_<title>/` in the current working directory.
- `YYYYMMDD` is today's date. Get it with `date +%Y%m%d`.
- `<title>` is a short slug derived from the article's main topic. Lowercase or keep Korean as-is, replace spaces with hyphens, strip filesystem-unsafe characters (`/ \ : * ? " < > |`), and keep it under ~40 characters.
- Because the folder name is keyed to the article's date and title, a different input article produces a different folder. If the same article is processed again on the same day, reuse the folder and overwrite the three files.

**Files:** write exactly three files, one per visual direction:
- `image_prompt_01.md`
- `image_prompt_02.md`
- `image_prompt_03.md`

Each file contains one complete prompt package in this exact structure:

```md
## Header Image Brief

| Field | Value |
|---|---|
| Core thesis | ... |
| Target reader | ... |
| Tone | ... |
| Visual metaphor | ... |
| Primary subject | ... |
| Composition | ... |
| Palette | ... |
| Avoid | ... |

## Copy-Paste Prompt

```text
...
```

## Negative Prompt

```text
...
```

## Recommended Settings

| Setting | Value |
|---|---|
| Aspect ratio | 5:2 |
| Style | ... |
| Detail level | ... |
| Text in image | none |
| Output use | article header, social preview |
```

The three files share the same article (so the brief's Core thesis / Target reader / Tone match), but each presents a distinct visual direction — different primary subject, composition, and palette.

## Prompt Construction Rules

The copy-paste prompt should be one coherent paragraph.

Include:
- subject
- scene
- material details
- lighting
- composition
- lens or rendering style if useful
- mood
- color palette
- negative space for article title if useful
- 5:2 aspect ratio

Do not include:
- analysis
- markdown
- JSON
- multiple competing concepts in one prompt
- instructions to the LLM about reading the article

## Quality Checklist

Before finalizing, check:
- The image concept reflects the article's argument, not only its keywords.
- The visual can be understood without reading text inside the image.
- The prompt avoids generic AI stock-image aesthetics.
- The subject is specific enough for an image model to render.
- The header works as a wide 5:2 article header and remains legible when cropped to a thumbnail.

## If The Draft Is Too Short

If the draft lacks enough context, produce the best prompt possible and add a short "Assumptions" row in the brief. Ask at most one follow-up question only if the missing context would change the image concept completely.
