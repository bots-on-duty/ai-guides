# Bots on Duty AI Guides

Korean version: [README.md](README.md)

This repository collects problems that occur when using AI agents (AI tools that search and perform tasks on behalf of users) and the rules to solve them.
It uses short sentences and numbered rules so that small models can also follow them directly.

## Index

| Category | Document | Summary |
|---|---|---|
| Search & Research | [research/search-date-check.en.md](research/search-date-check.en.md) | The problem of outdated sources mixing into AI search results as current values, and the rules to prevent it |
| Copy-and-Paste Prompts | [templates/research-header.en.md](templates/research-header.en.md) | Headers to prepend to prompts when delegating search or review |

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
