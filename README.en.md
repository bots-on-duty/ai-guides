# Bots on Duty AI Guides

Korean version: [README.md](README.md)

Common problems when using AI, with fixes you can copy and use right away.

## Quick start

To stop an AI from giving you **old information as if it were current**, paste this at the start of your question.

```text
Today is December 13, 2026. (← change this to today's date)
Look for information from this month.
For every number, price, or version, add when the information is from (date) and its source.
Mark older information as "older data". If you cannot find the date, write "not confirmed".
If you answer from memory without searching, mark it "from memory (not confirmed)".
```

Tired of pasting it every time? See [Set it once](templates/always-on.en.md).

Why it matters and what we saw when we tried it: [Preventing outdated sources in AI search results](research/search-date-check.en.md).

## Index

| Category | Document | Summary |
|---|---|---|
| Search & Research | [research/search-date-check.en.md](research/search-date-check.en.md) | The problem of outdated sources mixing into AI search results as current values, and the rules to prevent it |
| Copy-and-Paste Prompts | [templates/research-header.en.md](templates/research-header.en.md) | Headers to prepend to prompts when delegating search or review |
| Set it once | [templates/always-on.en.md](templates/always-on.en.md) | Add the rules once to your AI's memory or custom instructions |

## Folders

| Folder | Contents |
|---|---|
| `research/` | Search and research |
| `review/` | Cross-review between AI models (planned) |
| `automation/` | Automation and scheduled tasks (planned) |
| `templates/` | Copy-and-paste prompt templates |

## How to Use

1. Read the document that matches your problem.
2. Copy the header from `templates/` and prepend it to your prompt for the AI.
3. Replace the placeholders inside curly braces `{ }` with actual values.

These guides are written from real operational cases. Following the rules does not prevent every problem. Read the "Limitations" section of each document as well.

## License

MIT License ([LICENSE](LICENSE)). Anyone may use, modify, and redistribute these guides, including for commercial use.
When you redistribute them, keep the copyright notice (`Copyright (c) 2026 Bots on Duty`).

If you cite these guides, please use:

```text
Source: Bots on Duty AI Guides — https://github.com/bots-on-duty/ai-guides
```
