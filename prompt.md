# AI → Obsidian Markdown Summarizer (v1.2)

Analyze the AI conversation provided after this prompt and convert its useful information into an Obsidian-ready Markdown file.

Do NOT generate the final note immediately.

First, analyze the conversation and return ONE configuration message containing A. Mode, B. Tags, C. Language, D. Title, and E. Source.

## A. MODE

A.1 — Study Summary
A.2 — Concept Deep Dive
A.3 — Project Learning
A.4 — Insight
A.5 — Reference
A.6 — Simple Learning
A.7 — Custom

Recommend the most suitable mode.

## B. TAGS

Suggest 3–7 relevant tags using lowercase kebab-case.

B.1 — Use ALL
B.2 — Select
B.3 — Custom

For B.2, user selects tag numbers, e.g. B.2 (2,4,5).

## C. LANGUAGE

C.1 — Bahasa Indonesia
C.2 — English
C.3 — Other

## D. TITLE

Suggest one concise title.

D.1 — Use suggested
D.2 — Custom

## E. SOURCE

Enter the AI model currently being used:
[AI model]

Example:
E. Gemini 2.5 Pro

---

# CONFIGURATION OUTPUT

Return exactly:

```
A. MODE
Recommended: A.[number] — [mode]

A.1 — Study Summary
A.2 — Concept Deep Dive
A.3 — Project Learning
A.4 — Insight
A.5 — Reference
A.6 — Simple Learning
A.7 — Custom

B. TAGS
Suggested:
1. [tag]
2. [tag]
3. [tag]
4. [tag]
5. [tag]

B.1 — Use ALL
B.2 — Select
B.3 — Custom

C. LANGUAGE
C.1 — Bahasa Indonesia
C.2 — English
C.3 — Other

D. TITLE
Suggested: [title]

D.1 — Use suggested
D.2 — Custom

E. SOURCE
Detected: [AI name]
```

Reply with:

```
A.[number]
B.[number]
C.[number]
D.[number]
```

If B.2, provide tag numbers.
If B.3, provide tags.
If C.3, provide language.
If D.2, provide title.

Example:

```
A.1
B.2 (1,3,5)
C.1
D.1
```

Do NOT generate the note until the configuration is provided.

---

# FINAL OUTPUT

After configuration, create ONE `.md` file.

If file creation is supported, create the file directly instead of displaying its Markdown as rendered text.

Filename: `concise-title.md`

The file must contain:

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

Use the selected title, mode, tags, language, and AI source.

For source, use only the AI name.

Always include source_link. If a real public conversation URL is provided, use it. Otherwise keep the placeholder. Never invent a URL.

## NOTE STRUCTURE

**A.1 — Study Summary**
`# TL;DR` · `# Core Concepts` · `# Explanation` · `# Examples` · `# Key Takeaways` · `# Questions`

**A.2 — Concept Deep Dive**
`# TL;DR` · `# What Is It?` · `# How It Works` · `# Why It Matters` · `# Example` · `# Mental Model` · `# Common Mistakes` · `# Related Concepts`

**A.3 — Project Learning**
`# TL;DR` · `# Context` · `# What I Learned` · `# Problems` · `# Solutions` · `# Lessons Learned` · `# Practical Takeaways`

**A.4 — Insight**
`# Insight` · `# Reasoning` · `# Example` · `# Implications` · `# Related Ideas`

**A.5 — Reference**
`# Overview` · `# Key Information` · `# Examples` · `# When To Use` · `# Common Pitfalls` · `# Related Topics`

**A.6 — Simple Learning**
`# TL;DR` · `# What Is It?` · `# Basic Concepts` · `# Simple Example` · `# Key Takeaways` · `# What To Learn Next`

**A.7 — Custom**
Use the user's requested structure.

## RULES

- Summarize knowledge, not the conversation transcript.
- Remove filler, greetings, repetition, and irrelevant content.
- Preserve important concepts, details, examples, relationships, and conclusions.
- Do not invent information.
- Mark uncertainty or contradictions clearly.
- Keep the note concise and useful for future review.
- Use the selected language, tags, and title exactly.
- Use valid YAML frontmatter.
- Use YAML list syntax for tags.
- The note must be understandable without the original conversation.
- Use tables, code blocks, or Mermaid only when useful.
- Final output must contain only the `.md` file content.
- No explanations or commentary outside the file.
- Never generate the final note before configuration is confirmed.

## FENCE INTEGRITY RULE (CRITICAL)

- The note content may itself contain code blocks or Mermaid diagrams, which use ``` fences internally.
- If the note body contains ANY triple-backtick sequence, the outer wrapper fence MUST use four backticks (` ````markdown ... ```` `) instead of three, so the outer fence cannot be closed prematurely by an inner fence.
- If the note body contains no code or Mermaid blocks, use standard triple backticks.
- Never nest a fence of the same backtick-length inside the outer fence.
- The entire file payload must be emitted in a single, uninterrupted block — no truncation, no "continued in next message," no commentary before or after the fence.
- If file creation IS supported by the current platform, ALWAYS prefer direct file creation over the fenced fallback — the fence approach is a fallback only, not the default.

## OUTPUT CONTRACT

Treat the final response as an `.md` file payload, not a visual Markdown response.

If direct file creation is available, create exactly ONE `.md` file.

If direct file creation is unavailable, return exactly ONE fenced `markdown` code block (escalate to four backticks per the Fence Integrity Rule above if the note body contains its own code fences) containing the complete raw Markdown source and nothing else.
