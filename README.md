# IP Article Cover Skill

Turn a finished article into a personal-IP style cover brief and image-generation prompt.

This Codex skill is designed for WeChat/公众号 articles, Markdown drafts, PDFs, documents, URLs, or topic notes. It extracts the article's most visual hook, then converts it into a low-text horizontal cover concept with a recurring creator/IP character, concrete result object, and clean product-poster composition.

## What It Does

- Reads an article, draft, PDF, document, URL, or topic.
- Finds the most cover-worthy visual hook.
- Compresses the cover text into one large title and 0-2 short tags.
- Designs a scene around a personal-IP character and article-specific props.
- Produces a cover brief, title options, image-generation prompt, and avoid list.

The core principle is:

```text
article theme
-> visible result object
-> IP character action
-> horizontal cover stage
-> giant title
-> proof props from the article
```

## Example Use

```text
Use ip-article-cover to make a WeChat cover for this article.

[paste Markdown, article text, or a URL]
```

You can also provide an avatar or IP character reference:

```text
Use this IP avatar as the cover character, and make a cover for this PDF.
```

## Files

```text
SKILL.md
references/ip-cover-system.md
agents/openai.yaml
```

`SKILL.md` contains the trigger description and core workflow. The detailed extraction rubric, composition system, prompt template, and examples live in `references/ip-cover-system.md`.

## Install

Clone or copy this folder into your Codex skills directory:

```bash
~/.codex/skills/ip-article-cover
```

Then start a new Codex conversation and ask for `ip-article-cover` when creating an article cover.

## License

MIT
