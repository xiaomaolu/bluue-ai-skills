# Bluue AI Skills

[**English**](./README.md) | [简体中文](./README.zh-CN.md)

AI agent skills by Bluue, available under [MITNC-1.0](./LICENSE).

## Skills

### social-content-engine

A multilingual, cross-platform social-content engine for AI agents. It is installed as one skill bundle and internally handles routing, sparse-context enrichment, research, angle discovery, platform adaptation, writing, repurposing, hooks, style learning, and final quality review.

Highlights:

- works with sparse prompts instead of immediately producing generic copy
- researches current topics only when freshness or factual precision requires it
- supports X, LinkedIn, Instagram, Threads, Reddit, Facebook, TikTok/Douyin, YouTube, Xiaohongshu, Weibo, Telegram/Discord, plus a generic platform fallback
- supports English, Simplified/Traditional Chinese, Vietnamese, Japanese, Korean, and other model-supported languages
- transcreates across languages instead of defaulting to literal translation
- separates facts, reports, rumors, opinions, and community signals
- avoids invented first-person experience and fake authority
- uses angle scoring, platform-native adaptation, bounded retries, and a review quality gate
- includes multilingual anti-slop rules and evaluation cases

Examples:

```text
Use $social-content-engine to write an X post about Apple's foldable iPhone.
```

```text
使用 $social-content-engine 写一篇 LinkedIn，面向金融机构合规团队，解释 AI governance 为什么正在从政策走向运营控制。
```

```text
Use $social-content-engine to turn this English LinkedIn post into natural Vietnamese Facebook copy. Do not translate literally.
```

See [`social-content-engine/README.md`](./social-content-engine/README.md) for architecture and supported workflows.

### bluue-minimal-doodle

Turns people, works, concepts, events, places, objects, products, and brands into minimalist doodle illustrations. It ships as one skill with one default style and one optional style branch.

It supports:

- direct image generation through an available image-generation tool
- prompt-only output
- people, works, concepts, events, places, objects, products, and brands
- a default black-and-white rough literary style
- an optional bold flat style with exactly one controlled accent color
- optional reference images and independent variants
- automatic visual QA and focused regeneration

#### Style variants

Install only `bluue-minimal-doodle`. The two styles are internal variants of the same skill.

| What the user wants | Style |
|---|---|
| Black-and-white literary sketch, rough marker lines, lots of empty space | `rough-literary` |
| Thick smooth outlines, flat black shapes, larger characters or objects, one accent color | `bold-flat-accent` |
| No style specified | `rough-literary` |

Visual examples:

| `rough-literary` — default | `bold-flat-accent` — optional |
|---|---|
| <img src="./assets/examples/rough-literary-prediction-market.png" alt="Prediction market in the rough-literary style" width="480"> | <img src="./assets/examples/bold-flat-accent-bike-sharing.png" alt="Bike sharing in the bold-flat-accent style" width="480"> |

### bluue-infographic-series

Turns long-form content, reports, structured notes, concepts, processes, and data into a polished infographic or a coherent multi-image infographic series.

It helps agents:

- preserve the source language by default, while using English when no substantial source language is provided
- default to 9:16 unless the user specifies another format
- classify content into data, explainer, summary, process, or general visual structures
- split dense long-form material across multiple frames instead of overloading one canvas
- keep one coherent art direction across a series while varying composition frame by frame
- work with restrained icons, shapes, diagrams, photos, collage fragments, texture, illustration, and charts
- support diverse style families such as minimal, dark data, editorial, collage, Bauhaus, retro, art deco, punk, acid, Japanese graphic design, brutalist, and luxury modern
- lock a restrained palette across the series
- treat text fidelity as a release gate, especially for names, dates, figures, units, legal/technical terms, and multilingual output
- prefer deterministic typography when exact text cannot be reliably preserved through pure image generation

Example:

```text
Use $bluue-infographic-series to turn this research report into a 5-frame 9:16 visual series. Keep the source language, use one consistent editorial style, and make each frame focus on one takeaway.
```

### bluue-concept-exploration

Explore visual ideas for brands, logos, posters, websites, illustrations and videos. Compare distinct concepts or develop a chosen idea into a concrete scene. The five design skills can use it when installed alongside them.

Try [`$bluue-concept-exploration`](./bluue-concept-exploration/SKILL.md) with “How could the three exclamation marks in KT!!! convey an echo?”

### bluue-ui-design

A product UI design, implementation, revision, and audit skill built around Bluue's restrained interface preferences.

It helps agents:

- preserve the existing product system, real content, and authorized scope
- prioritize alignment, readable density, and clear information hierarchy
- organize primary, secondary, and tertiary functions into coherent task flows instead of crowding one surface
- reduce redundant explanatory copy and frame-within-frame composition
- avoid generic AI/SaaS defaults such as automatic purple palettes, unjustified gradients, uniform oversized radii and padding, template heroes, fake copy, equal-card grids, and shadow-heavy surfaces
- treat those patterns as contextual preferences rather than mechanical bans, while preserving intentional brand systems and references
- build real interactions and verify desktop and mobile results in the rendered interface
- report a concise color, typography, layout, and style summary after each reviewable version

Use it for Figma or screenshot implementation, visual refinement, content replacement, localization, responsive UI, and product-interface QA.

### blyue-web-design

A content-first web design workflow adapted from @blyue's web design methodology. It turns page goals and real content into visual direction, typography, layout, semantic design tokens, responsive implementation, and focused verification.

- covers new websites, landing pages, application interfaces, dashboards, and explicitly requested redesigns
- treats numerical scales and aesthetic rules as contextual defaults while preserving brand systems, required content, and task scope
- includes guidance for Chinese typography, accessible components, meaningful motion, and proportionate validation
- preserves the complete source methodology as an on-demand reference

Use this skill to establish a page's design direction and system. Use `bluue-ui-design` for reference implementation and refinements within an existing product interface.

```text
Use $blyue-web-design to design this landing page. Check the assumptions first, then define the visual direction and implement a responsive page using the real content.
```

See [`blyue-web-design/SKILL.md`](./blyue-web-design/SKILL.md).

### chart-selection

Selects charts by data structure and the main takeaway, covering flows, time, comparisons, composition, distributions, and multivariate views. Defines consistent visual encodings and checks readability and rendered output.

```text
Use $chart-selection to choose the clearest chart for this dataset and explain its visual encoding and how to read it.
```

See [`chart-selection/SKILL.md`](./chart-selection/SKILL.md).

### bluue-hand-drawn-explainer-video

A workflow and editable templates for vertical, hand-drawn concept explainer videos. Covers planning, fact checking, narration scripts, speech-driven SVG animation, music, rendering, and publishing copy.

- uses a 1080×1920 canvas, rough ink lines, and one accent color
- includes a Hanlon's razor example with Python templates and an HTML/SVG animation engine
- describes delivery of an MP4, a cover image, and a playable HTML version
- requires Python, NumPy, SoundFile, Playwright with Chromium, FFmpeg, and sherpa-onnx with a separately downloaded Kokoro model

Configure the model path, local rendering URL, fonts, and output filenames for your environment before running the templates.

```text
Use $bluue-hand-drawn-explainer-video to plan a two-minute video about confirmation bias. Include narration, scene ideas, and facts to verify.
```

See [`bluue-hand-drawn-explainer-video/SKILL.md`](./bluue-hand-drawn-explainer-video/SKILL.md) and the [template guide](./bluue-hand-drawn-explainer-video/templates/README.md).

### blue-software-engineering-gpt

A pre-coding workflow for feature work, bug fixes, scripts, and database migrations. Check assumptions and root causes, keep acceptance examples from becoming system constraints, and validate the change through its normal entry point. It includes focused checks for persisted state, approvals, retries, and external side effects.

Use `$blue-software-engineering-gpt` before a coding task. To make it the default for coding tasks, add that instruction to your Codex `AGENTS.md`.

See [the skill instructions](./blue-software-engineering-gpt/SKILL.md).

## Install

Clone the repository:

```bash
git clone https://github.com/xiaomaolu/bluue-ai-skills.git
```

Copy the skill you want into your Codex skills directory.

### PowerShell

```powershell
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\social-content-engine" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\bluue-minimal-doodle" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\bluue-infographic-series" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\bluue-concept-exploration" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\bluue-ui-design" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\blyue-web-design" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\chart-selection" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\bluue-hand-drawn-explainer-video" -Destination "$env:USERPROFILE\.codex\skills\"
Copy-Item -Recurse -LiteralPath ".\bluue-ai-skills\blue-software-engineering-gpt" -Destination "$env:USERPROFILE\.codex\skills\"
```

### macOS / Linux

```bash
cp -R ./bluue-ai-skills/social-content-engine ~/.codex/skills/
cp -R ./bluue-ai-skills/bluue-minimal-doodle ~/.codex/skills/
cp -R ./bluue-ai-skills/bluue-infographic-series ~/.codex/skills/
cp -R ./bluue-ai-skills/bluue-concept-exploration ~/.codex/skills/
cp -R ./bluue-ai-skills/bluue-ui-design ~/.codex/skills/
cp -R ./bluue-ai-skills/blyue-web-design ~/.codex/skills/
cp -R ./bluue-ai-skills/chart-selection ~/.codex/skills/
cp -R ./bluue-ai-skills/bluue-hand-drawn-explainer-video ~/.codex/skills/
cp -R ./bluue-ai-skills/blue-software-engineering-gpt ~/.codex/skills/
```

## License

Bluue’s original work is licensed under [MIT + NO CLAUDE (MITNC-1.0)](./LICENSE). Third-party material retains its original terms. See the [Elaya license](bluue-ui-design/references/LICENSE.elaya.txt) and [Impeccable notices](bluue-ui-design/references/NOTICE.impeccable.md).

Previously distributed MIT copies retain their original terms.
