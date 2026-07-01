# Personal IP Article Cover System

This reference describes how to turn an article into a clean, low-text personal-IP cover prompt.

## Core Mental Model

The cover is a small horizontal scene where a recurring IP character demonstrates the article's most concrete result.

```text
article theme
-> visual hook / result object
-> IP character action
-> horizontal stage
-> giant title
-> a few proof props
```

The cover should answer: "What can the reader make, understand, test, or get after reading this?"

## Article Extraction Rubric

Extract these fields:

1. **Article promise**: What benefit or answer does the article offer?
2. **Visible deliverable**: What concrete thing is produced, tested, opened, compared, or judged?
3. **Tools/products/platforms**: Which app, product, model, plugin, account, workflow, or platform matters?
4. **Usage scene**: Where does the action happen? Phone, browser, dashboard, document, design tool, cafe, store, classroom, studio, desktop.
5. **Visual nouns**: Objects that can appear on the cover: phone, note card, dashboard, checklist, preview window, photo strip, flowchart, PPT, receipt, search bar.
6. **Action verbs**: What should the IP character do? hold, point, present, search, compare, drag, operate, launch, explain, inspect.
7. **Tone**: practical, cute, techy, playful, trustworthy, cinematic, study-oriented, creator-workflow.

Choose the visual hook using this priority:

```text
visible result > tool interface > product/platform name > concrete metaphor > abstract idea
```

## Title Rules

Do not use the full article title as the cover title. Compress it.

Good title patterns:
- Tool output: `简历生成`, `找图插件`, `快速排PPT`
- Product/version: `TRAE SOLO`, `扣子3.0`, `Image 2`
- Method: `系统学习`, `分镜提示词`, `IP信息图`
- Result promise: `肖像照`, `定制桌宠`, `可编辑画板`
- Contradiction/judgment: `0粉分成`, `粉丝有用吗`, `别先涨粉`

Rules:
- Use one giant title.
- Keep it readable at thumbnail size.
- Add at most 1-2 short tags.
- Let props explain the nuance.

## IP Character Rules

The IP character is the memory anchor. It must be doing something related to the article.

If the user provides an avatar:
- Preserve the most recognizable traits: face shape, hairstyle, glasses, eye style, color palette, expression, and overall character age.
- Adapt clothing, pose, and props to the article.
- Do not turn the IP into an unrelated person.

If no avatar is provided:
- Use a generic friendly creator IP, unless the user specifies another identity.

Choose character form:
- **Realistic creator**: practical tutorials, product reviews, productivity tools.
- **Q-version / 3D cartoon creator**: personal IP, cute, approachable, social-platform content.
- **Creator + mascot / UI object**: tools, plugins, companions, platforms.
- **Themed role**: game, film, fantasy, short drama, strong story-world topics.

Good actions:
- holding the result object
- pointing to a UI card
- presenting a product icon
- using a phone, magnifying glass, tablet, laptop, or dashboard
- standing inside a generated interface
- interacting with a mascot, flow node, or metaphor object

Avoid static portrait-only covers.

## Composition System

Use a horizontal WeChat/公众号 cover ratio, often close to 2.35:1 or 16:9.

Reliable layout:

```text
giant title on left or upper band
+ IP character on right or center-right
+ result object in hand / foreground
+ 3-6 proof props around the stage
+ clean themed background
```

Composition types:

1. **Show-and-tell stage**
   - Character holds or presents the result.
   - Best for tutorials, plugins, dashboards, productivity tools.

2. **Product-world stage**
   - Character stands inside a large product/UI environment.
   - Best for product reviews and launch explanations.

3. **Metaphor stage**
   - Abstract article judgment becomes one visual metaphor.
   - Best for opinion/explainer articles.
   - Example: fans as amplifier, content as engine, traffic as light beam.

4. **Workflow-object stage**
   - Flowchart, storyboard, learning map, file pipeline, or card stack becomes the environment.
   - Best for methods and production workflows.

## Prop System

Props must come from the article.

Good props:
- UI panels, dashboards, browser sidebars, phone screens
- preview windows, export buttons, progress bars
- notes, cards, files, thumbnails, PPT pages, A4 sheets
- flow nodes, mind maps, storyboards, timelines
- platform icons, version labels, feature tags
- check marks, arrows, search bars, upload/download controls
- receipts, ratings, map pins, store photos for local-life content

Bad props:
- abstract glow only
- generic laptop with no article evidence
- unrelated stickers
- dense unreadable text blocks
- pure product logo without result context
- money piles, exaggerated income symbols, or "get rich quick" cues for monetization content

## Color and Mood

Match color to topic:
- productivity/tutorial: clean blue, white, light gray
- creator/IP/cute: coral, pink, orange, soft gradient
- office/resume: warm beige, cream, caramel
- design/image tools: pastel, glossy, colorful UI cards
- tech/product review: blue, purple, silver, glass UI
- video/story: darker cinematic blue/gray with timeline lights
- learning/method: sky blue, books, dashboard cards
- local-life/restaurant/review: orange-red, cream, green check, food/photo cards

Keep the page bright, clean, and modern unless the article itself needs a darker cinematic mood.

## Prompt Template

```text
公众号横版封面，宽屏比例，个人IP创作者封面。

固定IP主角：【describe the user's IP avatar if provided; otherwise describe a friendly creator character】。保持IP识别特征：【key traits】。人物以【form】出现在画面中，正在【action】。

本篇文章主题：【article theme】。
不要做文章摘要图，而是把文章里最具体、最可视化的结果物做成画面核心：【visible result object】。
画面像一个小舞台：【stage description】。

超大封面标题：【main title】。标题粗大醒目，适合公众号缩略图阅读，放在【position】，可以与人物/道具有轻微遮挡形成层次。
只出现这些短标签：【0-2 short tags】。不要出现长句，不要密集小字。

画面道具：【prop 1】、【prop 2】、【prop 3】、【prop 4】、【prop 5】。这些道具来自文章内容，像真实教程、测评或经验分享中会出现的功能证据。

整体风格：明亮、干净、现代、有创意，有轻科技感，信息密度适中但不杂乱，第一眼看到人物和标题，第二眼看懂这篇文章能得到什么。

避免：纯文字海报，纯产品截图，无人物封面，抽象科技背景，过多文字，长句，复杂流程图，廉价模板感，和文章无关的装饰。
```

## Analysis Output Template

```markdown
**文章到封面**
| 项 | 提取结果 |
|---|---|
| 文章承诺 |  |
| 可视化结果物 |  |
| 产品/平台 |  |
| 使用场景 |  |
| IP动作 |  |
| 道具 |  |
| 情绪色彩 |  |

**标题候选**
1. 
2. 
3. 

**推荐封面方案**
[brief]

**生图提示词**
[prompt]

**避坑**
[negative prompt]
```

## Example Mappings

### AI Resume Generator

- Visual result: resume cards and A4 preview.
- Props: format buttons, upload/export UI, resume preview.
- IP action: hold a resume or point to a generator dashboard.
- Title: `简历生成`.

### Search Plugin

- Visual result: search sidebar and reference image cards.
- Props: magnifying glass, browser frame, search bar, image cards.
- IP action: search or inspect results.
- Title: `找图插件`.

### Learning Method

- Visual result: study dashboard or knowledge map.
- Props: books, goal cards, resource list, self-test card.
- IP action: point to a learning map.
- Title: `系统学习`.

### Local-Life Creator Monetization

- Visual result: creator dashboard with enabled status and traffic props.
- Props: phone UI, review cards, store photos, rating stars, traffic badge, check mark.
- IP action: show the phone and hold a metaphor object such as an amplifier.
- Title: `0粉分成` or `粉丝有用吗`.
