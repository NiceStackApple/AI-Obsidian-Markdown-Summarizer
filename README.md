# AI → Obsidian Markdown Summarizer

A prompt that turns any AI chat transcript into a clean, structured, Obsidian-ready `.md` note — instead of a raw copy-paste of the conversation.

Paste it as a system/custom prompt, then paste your conversation after it. The AI will **ask you to confirm mode, tags, language, and title before writing anything**, so you never get a note structured the wrong way by default.

## Why

Copy-pasting AI chats into Obsidian usually gives you an unstructured wall of text with no frontmatter, no consistent tagging, and no separation between "what was said" and "what's actually worth keeping." This prompt forces a config step first, then outputs a single valid `.md` file with YAML frontmatter, a chosen note structure, and only the distilled knowledge — not the back-and-forth.

## How it works

1. **You provide the prompt + a conversation transcript.**
2. **The AI replies with a configuration menu** — no note is generated yet:
   - **A. Mode** — 7 note structures to choose from (Study Summary, Concept Deep Dive, Project Learning, Insight, Reference, Simple Learning, Custom)
   - **B. Tags** — 3–7 suggested kebab-case tags, pick all / select / custom
   - **C. Language** — Bahasa Indonesia / English / other
   - **D. Title** — suggested title or your own
   - **E. Source** — the AI model detected/used
3. **You reply with a short config string**, e.g.:
   ```
   A.1
   B.2 (1,3,5)
   C.1
   D.1
   ```
4. **The AI generates exactly one `.md` file** with valid YAML frontmatter and the note body structured per the chosen mode.

## Modes

| Mode | Structure |
|---|---|
| A.1 Study Summary | TL;DR · Core Concepts · Explanation · Examples · Key Takeaways · Questions |
| A.2 Concept Deep Dive | TL;DR · What Is It? · How It Works · Why It Matters · Example · Mental Model · Common Mistakes · Related Concepts |
| A.3 Project Learning | TL;DR · Context · What I Learned · Problems · Solutions · Lessons Learned · Practical Takeaways |
| A.4 Insight | Insight · Reasoning · Example · Implications · Related Ideas |
| A.5 Reference | Overview · Key Information · Examples · When To Use · Common Pitfalls · Related Topics |
| A.6 Simple Learning | TL;DR · What Is It? · Basic Concepts · Simple Example · Key Takeaways · What To Learn Next |
| A.7 Custom | Whatever structure you request |

## Frontmatter

Every note is generated with this YAML block:

```yaml
---
title: ""
type: ""
tags:
  - ""
source: ""
source_link: "[Place your AI conversation public link here]"
created: YYYY-MM-DD
---
```

## Usage

1. Copy the contents of [`prompt.md`](./prompt.md).
2. Paste it into your AI of choice (tested with Claude and Gemini) as a system prompt or the first message.
3. Paste the AI conversation you want summarized right after it.
4. Answer the configuration prompt (mode / tags / language / title).
5. Get one clean `.md` file — drop it straight into your Obsidian vault.

## Notes on reliability

- The prompt includes a **fence integrity rule**: if a generated note contains its own code blocks or Mermaid diagrams, the model is instructed to escalate the outer wrapper to four backticks so the file doesn't get cut off mid-render (a known failure mode on some models when the fallback code-block output path is used instead of native file creation).
- If your platform supports direct file creation (e.g. Claude's Artifacts / file tools), the prompt instructs the model to prefer that over the raw fenced-code fallback.

## License

MIT — see [LICENSE](./LICENSE).
