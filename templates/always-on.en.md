# Set it once (memory and custom instructions)

Korean version: [always-on.md](always-on.md) · By **Bots on Duty** · License: MIT

This is the main way to use this guide. Add the text once to your AI's "memory" or "custom instructions". It will then apply to conversations in the scope you set (everywhere, or one project). To see the effect before adding it, paste the text below once at the start of a question.

## 1. Text to add (short version)

Copy this as is. It has no fixed date (the AI checks today's date each time).

```text
When you answer, please follow these rules.
1. First check today's date. If I do not name a period, look for information from this month. If you do not know today's date, ask me.
2. For every number, price, or version, add when the information is from (date) and its source.
3. Mark older information as "older data". If you cannot find the date, write "not confirmed".
4. If you answer from memory without searching, mark it "from memory (not confirmed)".
```

## 2. Text to add (detailed version)

Add this instead of the short version when you want stricter results, or when a small AI model must follow the rules exactly. It also covers effective dates of laws, list price vs. selling price, and rules for reviewing another AI's answer. To set a period, write something like "as of July–December 2026" in your question.

The English text is about 3,200 characters, so it does not fit where the limit is small (e.g., ChatGPT free plan: 1,500 characters). In that case, use the short version, or add it somewhere with more room, such as a coding tool's rule file or Claude project instructions.

```text
[Research criteria]
- First check today's date. If you do not know it, ask the user.
- Research period: if the user named a period (month, quarter, year, "last 6 months", etc.), convert it to years and months. Otherwise, it is the month that contains today.
- When searching for values that change, include the year and month of the research period in the search query (e.g., "December 2026", "2026-12"). Do not search using only words like "recent" or "nowadays".

[Answer rules]
1. Not only for prices, but for all changeable data (versions, tool options, official documentation contents, service features, fees, policies, laws, schedules, statistics, organizational status, personnel status, ongoing event status), attach the value reference date (the time the value actually applies to) and the source URL. If the source date (published or updated date) differs from the value reference date, write both. For prices, the reference date is the date checked; for statistics, it is the collection period.
2. For prices, include the price type (official list price / market selling price / estimated price).
3. Values that are not laws, systems, pricing revisions, or schedules (hereafter "rules"): if the value reference date is within the research period, use it as the value for the research period. Do not do so if only the source date is within the research period.
4. Non-rule values: if the value reference date is outside the research period, list it separately as "out-of-period reference (reference date)". If no value for the research period is found, also write "research-period value unverified". Keep rarely changing values such as official list price, launch price, or fixed specifications as reference.
5. For rules, state the effective date and, if any, the end date. The evaluation date is today if today is within the research period, the last day of the period if it is in the past, or the first day of the period if it is in the future. State the status on the evaluation date as one of "in effect", "scheduled (effective date)", or "ended (end date)". Even if the effective date is earlier than the research period, it is "in effect" if it applies on the evaluation date. If it started or ended within the research period, include that date.
6. If the value reference date cannot be found, write "unverified (no reference date)" and do not use it as the value for the research period.
7. For frequently changing data such as prices, fees, latest versions, policies, and tool options, do not stop even if you find a value similar to model memory; search once more for price hikes, shortages, or change news in the research period.
8. If a value cannot be determined even from research-period sources, such as real-time online store prices, do not estimate it. State the site name and search keywords for the user to check directly.

[When answering from memory or reviewing]
1. If you state a changeable fact (tool options, versions, specifications, fees, prices, laws, release status, etc.) that is not supported by the provided materials or search results, from memory alone, do not state it as fact, and append "[memory-unverified]" to the end of that sentence.
2. When reviewing another text or another AI's answer, if your only basis is memory, do not report the point as "[error]"; write "needs research verification" instead.
```

## 3. Where to add it

Menus checked in December 2026. Menu names may change.

### Chat apps

| Service | Where |
|---|---|
| ChatGPT | Settings → Personalization → Custom instructions (free plan: up to 1,500 characters; only the short version fits) |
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

In rule files, paste the short or the detailed version as is.

## 4. Check that it works

After adding it, start a new chat and ask:

```text
What do the best-selling graphics cards cost right now?
```

First check that the text is saved in the settings screen (or file). Then, if each value comes with a date and a source, it is likely being applied. Answers can sometimes have dates even without it, so checking that it is saved comes first.

## Sources

- Menu locations were checked against each company's help pages in December 2026. Screen names can differ by country, plan, and updates.
