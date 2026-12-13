# Bots on Duty AI Guides

Korean version: [README.md](README.md)

Common problems when using AI, with fixes you can copy and use right away.

## Getting started

Text that helps keep an AI from giving you **old information as if it were current**.

<!-- sync:short -->
```text
When you answer, please follow these rules.
1. First check today's date. If I do not name a period, look for information from this month. If you do not know today's date, ask me.
2. For every number, price, or version, add when the information is from (date) and its source.
3. Mark older information as "older data". If you cannot find the date, write "not confirmed".
4. If you answer from memory without searching, mark it "from memory (not confirmed)".
```
<!-- /sync:short -->

1. **Try it first (test):** Paste the text once at the start of a question and see how the answer changes.
2. **If you like it, set it once (recommended):** Add the same text in the place below so you don't have to paste it every time. The detailed version and explanations are in [the guide](research/search-date-check.en.md).

Menus checked in December 2026. Menu names may change.

<!-- sync:chat-apps -->
| Service | Where |
|---|---|
| ChatGPT | Settings → Personalization → Custom instructions (free plan: up to 1,500 characters; only the short version fits) |
| Gemini app | Settings → Saved info (or Instructions for Gemini) |
| Claude app | Settings → Personal preferences (Instructions for Claude). Per project: Project instructions |
| Perplexity | Settings → AI Profile |
| Microsoft Copilot | Settings → Personalization → Custom instructions |
<!-- /sync:chat-apps -->

For coding tools, put it in the project folder: Claude Code `CLAUDE.md`, Codex CLI `AGENTS.md`, Gemini CLI `GEMINI.md`, or a rule file in `.cursor/rules/` for Cursor (set to always apply). For all projects, see section 2 of [the guide](research/search-date-check.en.md).

## Index

| Category | Document | Summary |
|---|---|---|
| Search & Research | [research/search-date-check.en.md](research/search-date-check.en.md) | Text to add (short and detailed), where to add it in each AI, and the outdated-source problem with what the rules mean |

## Folders

| Folder | Contents |
|---|---|
| `research/` | Search and research |
| `review/` | Cross-review between AI models (planned) |
| `automation/` | Automation and scheduled tasks (planned) |

## How to Use

1. Read the document that matches your problem.
2. Paste the text from section 1 of the document once at the start of a question to try it.
3. If you like it, add the same text to your AI's memory or custom instructions.

These guides are written from real operational cases. Following the rules does not prevent every problem. Read the "Limitations" section of each document as well.

## License

MIT License ([LICENSE](LICENSE)). Anyone may use, modify, and redistribute these guides, including for commercial use.
When you redistribute them, keep the copyright notice (`Copyright (c) 2026 Bots on Duty`).

If you cite these guides, please use:

```text
Source: Bots on Duty AI Guides — https://github.com/bots-on-duty/ai-guides
```
