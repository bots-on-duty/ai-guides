# Set it once (memory and custom instructions)

Korean version: [always-on.md](always-on.md) · By **Bots on Duty** · License: MIT

This is the main way to use this guide. Add the text once to your AI's "memory" or "custom instructions". It will then apply to conversations in the scope you set (everywhere, or one project). To see the effect before adding it, paste the text below once at the start of a question.

## 1. Text to add

Copy this as is. It has no fixed date (the AI checks today's date each time).

```text
When you answer, please follow these rules.
1. First check today's date. If I do not name a period, look for information from this month. If you do not know today's date, ask me.
2. For every number, price, or version, add when the information is from (date) and its source.
3. Mark older information as "older data". If you cannot find the date, write "not confirmed".
4. If you answer from memory without searching, mark it "from memory (not confirmed)".
```

## 2. Where to add it

Menus checked in December 2026. Menu names may change.

### Chat apps

| Service | Where |
|---|---|
| ChatGPT | Settings → Personalization → Custom instructions (free plan: up to 1,500 characters; this text fits) |
| Gemini app | Settings → Saved info (or Instructions for Gemini) |
| Claude app | Settings → Personal preferences (Instructions for Claude). Per project: Project instructions |
| Perplexity | Settings → AI Profile |
| Microsoft Copilot | Settings → Personalization → Custom instructions |

### Coding tools (rule files)

| Tool | File (all projects / this project only) |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` / `CLAUDE.md` in the project |
| OpenAI Codex CLI | `~/.codex/AGENTS.md` / `AGENTS.md` in the project |
| Gemini CLI | `~/.gemini/GEMINI.md` / `GEMINI.md` in the project |
| Cursor | Rules in settings / a rule file in `.cursor/rules/` in the project (set to always apply) |

`~` means your home folder. "In the project" means a file at the top of your work folder.

In rule files, paste the text above. The [long version](research-header.en.md) has blanks such as `{Target YYYY-MM}` that you fill in for each question, so the short text above is better for always-on use.

## 3. Check that it works

After adding it, start a new chat and ask:

```text
What do the best-selling graphics cards cost right now?
```

First check that the text is saved in the settings screen (or file). Then, if each value comes with a date and a source, it is likely being applied. Answers can sometimes have dates even without it, so checking that it is saved comes first.

## Sources

- Menu locations were checked against each company's help pages in December 2026. Screen names can differ by country, plan, and updates.
