---
name: everlight-ai-cover-system
description: Generate Everlight AI editorial Xiaohongshu covers and prompts with restrained newspaper-style hierarchy, Chinese insight headlines, side categories, and emotionally matched smooth digital illustration scenes. Use when creating 外刊式头图, 小红书头图, Everlight AI covers, slow editorial cover prompts, reflective growth covers, psychological observation covers, social observation covers, or cover diagnostics for this visual system.
---

# Everlight AI Cover System

## Overview

Use this skill to turn a reflective topic, insight, article title, or short sentence into an Everlight AI editorial Xiaohongshu cover system.

The default result is not a generic poster. It is a restrained 3:4 cover with an upper editorial typography zone and a lower emotional illustration zone.

## Default Brand

- Masthead: `Everlight AI`
- Slogan: `FOR A SLOWER WISER YOU.`
- Canvas: `3:4 vertical Xiaohongshu cover, 1080x1440 style`
- Default side categories:
  - `成长&自我`
  - `心理&认知`
  - `社会观察`
  - `拾光阅览室`

If the user provides a different masthead, slogan, year, issue number, or category list, use the user's values.

## Workflow

1. Identify the content structure before writing or generating:
   - Definition
   - Flow
   - Comparison
   - Hierarchy
   - Cause-effect
   - Checklist
   - Time
   - Matrix
2. For this cover system, prefer:
   - `Hierarchy` for editorial layout
   - `Cause-effect` for growth and psychology topics
   - `Comparison` for comfort-zone, social contrast, or before-after insights
   - `Definition` for short existential statements
3. Create the cover plan in this order:
   - Structure judgment
   - Core insight
   - Chinese main headline
   - English editorial title
   - Bilingual description
   - Side categories
   - Illustration scene
   - Finished image prompt
   - QA checklist
4. Generate directly with image generation only when the user explicitly asks to generate images.
5. For production-grade text accuracy, recommend a two-stage process: generate the illustration/background first, then typeset the text in Figma, Canva, HTML/CSS, or another deterministic layout tool.

## Output Format

When planning or prompting, use this structure:

```markdown
# 结构判断
# 核心洞察
# 中文主标题
# English Title
# 中英文说明文案
# 侧栏栏目
# 插画场景
# 生图提示词
# 版式检查清单
# 禁止项
```

When the user asks to generate images directly, produce one complete finished-cover prompt per image.

## References

Read only the reference file needed for the current task:

- For layout or visual hierarchy, read `references/layout-rules.md`.
- For headline rewriting and bilingual copy, read `references/copywriting-rules.md`.
- For finished image prompts, read `references/prompt-rules.md`.

## Hard Rules

- Do not copy `THE OBSERVER` or another creator's masthead.
- Do not use the original example account's branding, watermark, handle, or exact layout identity.
- Do not skip structure judgment when the task involves visual, color, prompt, infographic, or cover work.
- Do not turn reflective topics into motivational slogans.
- Do not use pencil texture, watercolor wash, faded paper grain, sketch shading, aged paper effects, cheap glow, cyber-blue excess, noisy gradients, over-cute cartoon styling, QR codes, fake logos, or watermarks.
- Keep the output maintainable: name the changed files, reason, impact, validation, and rollback path when modifying this skill.
