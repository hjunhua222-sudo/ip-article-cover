---
name: ip-article-cover
description: Generate personal-IP style article cover briefs and image prompts from a WeChat/公众号 article, Markdown draft, PDF, document, URL, or user-provided topic. Use when the user asks for article cover images, 公众号封面, 文章封面, IP封面, cover prompt generation, extracting visual keywords from an article, or creating a low-text creator/IP cover with a character, concrete article deliverable, and clean product-poster composition.
---

# IP Article Cover

## Goal

Turn a finished article into a personal-IP cover concept. The cover should not be a dense article summary. It should be a clean horizontal scene where a recurring IP character demonstrates the article's most visual result, tool, method, or deliverable.

## Workflow

1. Ingest the article.
   - If the user provides Markdown or pasted text, read it directly.
   - If the user provides a PDF or document, extract enough text to understand title, promise, structure, examples, and conclusion.
   - If the user provides a URL, fetch the page when possible and extract title, description, cover image, and body text.
   - If only a topic is provided, continue with a topic-only brief and state that confidence is lower.

2. Extract the visual cover brief automatically.
   - Do not ask the user to manually provide keywords unless the article cannot be accessed.
   - Identify the article promise, concrete deliverable, tools/products, usage scene, visual nouns, action verbs, and tone.
   - Prefer the most visible result over the most abstract idea.

3. Convert the article into a cover stage.
   - Choose one large cover title, usually 2-6 Chinese characters/words or a short product name.
   - Allow at most 1-2 very short supporting tags.
   - Choose a personal-IP character role and action.
   - Build a horizontal stage using props from the article: UI panels, documents, cards, buttons, devices, preview windows, flow nodes, product icons, photos, or result artifacts.

4. Produce a usable output package.
   - Article-to-cover analysis table.
   - Title options.
   - Recommended cover direction.
   - Complete image-generation prompt.
   - Negative prompt / avoid list.
   - Optional variants only when helpful.

5. If the user asks for the actual image and an image-generation tool is available, generate the cover using the prompt. If the user provides an IP avatar, preserve its recognizable traits and adapt the clothing, pose, and props to the article.

## Core Rule

Anchor the cover in the article's **visible deliverable/result object**, not only in the article title.

Examples:
- A resume generator article becomes resume cards, export buttons, A4 preview, and a character presenting the result.
- A search plugin article becomes a browser search panel, magnifying glass, image cards, and a character searching.
- A learning method article becomes a study dashboard, books, goal cards, and a character pointing to a knowledge map.
- A creator monetization article becomes a creator dashboard, status badge, traffic/interaction props, and a character presenting a key judgment.

## Low-Text Rule

Keep cover text minimal:

```text
1 giant title
+ 0-2 short tags
+ visual props explain the rest
```

Avoid long sentences, full flowcharts, dense labels, and paragraph-like explanations inside the image.

## Style Reference

For the detailed extraction rubric, composition rules, title patterns, prompt template, and examples, read `references/ip-cover-system.md` when doing a real cover task or when the user asks how the system works.

## Default Output Format

Use this structure unless the user asks otherwise:

```markdown
**封面判断**
[1-2 sentences explaining the selected visual hook]

**关键词**
- 主标题：
- 短标签：
- 结果物：
- IP动作：
- 场景：
- 道具：

**生图提示词**
[complete prompt]

**避坑**
[short negative prompt / avoid list]
```
