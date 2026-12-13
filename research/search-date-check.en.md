# Preventing Outdated Sources from Mixing into AI Search Results

Korean version: [search-date-check.md](search-date-check.md) · By **Bots on Duty** · License: MIT

## 30-second summary

- **Problem:** When an AI searches the web, it sometimes gives you **old information as if it were current**. This happens with prices, versions, laws, and statistics.
- **What happened to us:** We asked for a graphics card price. The AI said KRW 4–6 million. The real price was about KRW 11 million.
- **Fix:** **Add [the text in section 1](#1-text-to-add) once** to your AI's memory or custom instructions. You can test it first by pasting it once at the start of a question.
- **What we saw:** In a small test where a similar rule text with today's date was pasted before the question (a few questions, a few runs each), the AI added a date to each value about twice as often, so older data became easier to tell apart. We did not measure the effect separately when the text is saved in memory or custom instructions. It does not always prevent wrong answers. Double-check important values yourself.

You can add it to AIs that support memory or custom instructions, such as ChatGPT, Gemini, and Claude. Results may differ by AI.

---

Sections 1–3 show how to use it right away. Section 4 onward explains why it matters and what the rules mean.

## 1. Text to add

First paste it once at the start of a question and see how the answer changes (a test). If you like it, add the same text to your AI's "memory" or "custom instructions". It will then apply to conversations in the scope you set (everywhere, or one project). It has no fixed date, so you can keep using it.

### Short version (start here)

<!-- sync:short -->
```text
When you answer, please follow these rules.
1. First check today's date. If I do not name a period, look for information from this month. If you do not know today's date, ask me.
2. For every number, price, or version, add when the information is from (date) and its source.
3. Mark older information as "older data". If you cannot find the date, write "not confirmed".
4. If you answer from memory without searching, mark it "from memory (not confirmed)".
```
<!-- /sync:short -->

### Detailed version (stricter)

Add this instead of the short version when a small AI model must follow the rules exactly. It also covers effective dates of laws, list price vs. selling price, and rules for reviewing another AI's answer. To set a period, write something like "as of July–December 2026" in your question.

```text
[Research criteria]
- First check today's date. If you do not know it, ask the user.
- Set the research period before searching. Research period: if the user named a period (month, quarter, year, "last 6 months", etc.), convert it to years and months. Otherwise, it is the month in which the question is asked.
- At the start of the answer, write today's date and the research period as absolute year and month (e.g., "December 2026").
- When searching for values that change, include the year and month of the research period in the search query (e.g., "December 2026", "2026-12"). Do not search using only words like "recent" or "nowadays".

[Answer rules]
1. Not only for prices, but for all changeable data (versions, tool options, official documentation contents, service features, fees, policies, laws, schedules, statistics, organizational status, personnel status, ongoing event status), attach the value reference date (the time the value actually applies to) and the source URL. If the source date (published or updated date) differs from the value reference date, write both. For prices, the reference date is the date checked; for statistics, it is the collection period.
2. For prices, include the price type (official list price / market selling price / estimated price), and do not mix list and selling prices.
3. In these rules, "rules" means laws, systems, pricing revisions, and schedules. For values that are not rules: if the value reference date is within the research period, use it as the value for the research period. Do not do so if only the source date is within the research period.
4. Non-rule values: if the value reference date is outside the research period, do not mark it "unverified"; list it separately as "out-of-period reference (reference date)" with its date. If no value for the research period is found, also write "no research-period data found". Keep rarely changing values such as official list price, launch price, or fixed specifications as reference.
5. For rules, state the effective date and, if any, the end date. The evaluation date is today if today is within the research period, the last day of the period if it is in the past, or the first day of the period if it is in the future. State the status on the evaluation date as one of "in effect", "scheduled (effective date)", or "ended (end date)". Even if the effective date is earlier than the research period, it is "in effect" if it applies on the evaluation date. If it started or ended within the research period, write that date next to the status.
6. For values that are not rules, if the value reference date cannot be found, write "unverified (no reference date)" and do not use it as the value for the research period.
7. For frequently changing data such as prices, fees, latest versions, policies, and tool options, do not stop even if you find a value similar to model memory; search once more for price hikes, shortages, or change news in the research period. Fixed specifications that do not change need no extra search.
8. If a value cannot be determined even from research-period sources, such as real-time online store prices, do not estimate it. State the site name and search keywords for the user to check directly.

[When answering from memory or reviewing]
1. If you state a changeable fact (tool options, versions, specifications, fees, prices, laws, release status, etc.) that is not supported by the provided materials or search results, from memory alone, do not state it as fact, and append "[memory-unverified]" to the end of that sentence.
2. When reviewing another text or another AI's answer, if your only basis is memory, do not report the point as "[error]"; write "needs research verification" instead.
3. When you receive another AI's review or advice, do not accept claims marked "[memory-unverified]" or "needs research verification" as fact. If such a claim would change the result, verify it by searching first.
```

The English text is about 3,900 characters, so it does not fit where the limit is small (e.g., ChatGPT free plan: 1,500 characters). In that case, use the short version, or add it somewhere with more room, such as a coding tool's rule file or Claude project instructions.

## 2. Where to add it

Menus checked in December 2026. Menu names may change.

### Chat apps

<!-- sync:chat-apps -->
| Service | Where |
|---|---|
| ChatGPT | Settings → Personalization → Custom instructions (free plan: up to 1,500 characters; only the short version fits) |
| Gemini app | Settings → Saved info (or Instructions for Gemini) |
| Claude app | Settings → Personal preferences (Instructions for Claude). Per project: Project instructions |
| Perplexity | Settings → AI Profile |
| Microsoft Copilot | Settings → Personalization → Custom instructions |
<!-- /sync:chat-apps -->

### Coding tools (rule files)

| Tool | File (all projects / this project only) |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` / `CLAUDE.md` in the project |
| OpenAI Codex CLI | `~/.codex/AGENTS.md` / `AGENTS.md` in the project |
| Gemini CLI | `~/.gemini/GEMINI.md` / `GEMINI.md` in the project |
| Cursor | Rules in settings / a rule file in `.cursor/rules/` in the project (set to always apply) |

`~` means your home folder. "In the project" means a file at the top of your work folder.

In rule files, paste the short or the detailed version as is.

## 3. Check that it works

After adding it, start a new chat and ask:

```text
What do the best-selling graphics cards cost right now?
```

First check that the text is saved in the settings screen (or file). Then, if each value comes with a date and a source, it is likely being applied. Answers can sometimes have dates even without it, so checking that it is saved comes first.

---
## 4. Problem

Some AI search tools (features that find and summarize web sources) do not have a date filter (a feature that selects only documents from a specific period).
The search tool used in this document's case also had no date filter.
Without a date filter, outdated sources can mix into results as current values without date labels.

Two dates used in this document:
- Source date: The date a webpage was published or updated.
- Value reference date: The time the value actually applies to. Example: the date a price was checked, the period statistics were collected, or the date a version was released.
- These two dates can differ. Example: an article posted in December may cite June statistics. In that case, the value reference date is June.

Outdated source mixing does not happen only with prices.
The same problem can happen with any data that changes over time, such as the following:

- Prices and fees
- Software versions and tool options (selectable flags or parameters for commands or settings)
- Official documentation contents and service features
- Policies, laws, systems, and schedules
- Statistics, organizational status, personnel status, and ongoing event status

## 5. Real Case (December 2026)

In December 2026, a user asked for the domestic price of a high-end graphics card.

- First answer before applying the rules: Reported KRW 4 million to KRW 6 million from 2025 to early 2026 sources as if it were the current price.
- Second answer before applying the rules: Reported prices in the KRW 7 million range even after adding the year and month to the search query.
- Value checked directly by the user: The domestic online store price was about KRW 11 million.
- Answer after applying the rules:
  1. Stated `'No December 2026 data found'` (Korean: `'2026년 12월 자료를 찾지 못함'`) first.
  2. Listed the October to November 2026 market selling price of KRW 10.8 million to KRW 11.9 million separately as `'out-of-period reference (reference date: October to November 2026)'` (Korean: `'기간 외 참고(기준 시점: 2026년 10~11월)'`).
  3. Provided the site and search keywords for the user to check directly.

## 6. Causes (Observed Phenomena and Estimates from the Case)

Below are the phenomena observed in this case and the causes estimated from them. They are not confirmed to apply identically to all tools.

1. Observation: Source dates were missing from search summaries. Estimate: Dates were dropped during summarization, or the search index (the process of collecting web documents into a search list) was delayed.
2. Observation: The AI stopped searching after finding a number close to the launch-era price. Estimate: It stopped when a number matched model memory (knowledge the model learned up to its training cutoff).
3. Observation: Outdated sources still mixed in even with a verbal rule saying "use recent sources." Estimate: A verbal rule alone cannot make the search tool filter by time period.

## 7. What the rules mean

Why the rules in the detailed version (section 1) are needed, and meanings left out to keep it short. Section 1 is the reference for the rule text itself.

- Set the research period before searching. Research period: if the user says "last 6 months", convert it to years and months. For example, "last 6 months" in December 2026 means July–December 2026. Searching only with "recent" or "nowadays" lets old sources slip in when the tool has no date filter.
- Value reference date: of the two dates in section 4, the value reference date is what counts. A recently posted page can describe an old value.
- Price types: the official list price is set by the manufacturer, the selling price is what the market actually charges, and an estimated price is a guess. In the case, the wrong answer used the launch-era price as the current selling price.
- Status of rules:
  - "in effect": applies on the evaluation date. Even if the effective date is earlier than the research period, it is "in effect" if it applies on the evaluation date.
  - "scheduled (effective date)": starts after the evaluation date.
  - "ended (end date)": abolished or expired on or before the evaluation date. It is "ended" even if it ended within the research period.
- Searching once more: the AI tended to stop once it found a number close to its memory (section 6). So for frequently changing data, it searches once more for change news in the research period. Fixed specifications are the exception.
- Answering from memory: when an AI answers facts not in the question or materials without searching, it relies on information up to its training cutoff. So sentences based only on memory get "[memory-unverified]", and a point based only on that is written as "needs research verification", not "[error]".
- For people who build search tools: before searching starts, the tool must automatically put today's date and the research period as absolute year and month (e.g., `December 2026`, `2026-12`) at the start of the prompt. That is more reliable than relying on users to add or paste it.

## 8. Acceptance Criteria for the Receiving Side

The AI and user producing the final answer from search or review results must follow the criteria below.

1. Non-rule values: If the value reference date is within the target period, accept it as the target-period value. If the value reference date is outside the target period or missing, you must not accept it as the target-period value. You must not accept a value based only on its source date being within the target period.
2. Rules (laws, systems, pricing revisions, schedules): Even if the effective date is outside the target period, use it as an active value if its status on the evaluation date is `'in effect'` (Korean: `'적용 중'`). List `'scheduled'` (Korean: `'적용 예정'`) and `'ended'` (Korean: `'종료됨'`) separately with their dates.
3. If a figure mixes official list price and market selling price, you must treat it as `'unverified'` (Korean: `'미확인'`) and must not use it.
4. If the user has a directly verified value and its target, conditions, and time match the question, prioritize the user's directly verified value over AI search results. If any of the target, conditions, or time differs, list it only as reference. When using a user-verified value, you must include the verification date, target, and conditions.

## 9. Examples

### Example 1: Price Search

- Input: `Tell me the December 2026 domestic market selling price of a high-end graphics card.`
- Correct answer:
  - `'No December 2026 data found'` (Korean: `'2026년 12월 자료를 찾지 못함'`).
  - `'out-of-period reference'` (Korean: `'기간 외 참고'`) (reference date: October to November 2026, price type: market selling price): KRW 10.8 million to KRW 11.9 million (Source: In an actual answer, write the full URL of the product page showing that price. The URL is omitted in this example).
  - How to check directly: Search by product name on a domestic price comparison site (e.g., Danawa) and filter by standalone unit, lowest price first, and exclude out-of-stock items.
- Wrong answer:
  - `The current price is in the KRW 4 million to KRW 6 million range.`
  - Why it is wrong: It used 2025 to early 2026 data as a current value without a reference date. Price type and source URL are missing.

### Example 2: AI-to-AI Review and Consultation

- Input: `Review whether the command option was removed in the latest version.` (Relevant official documentation not provided)
- Correct answer:
  - `I recall that the option in question was renamed in the latest version [memory-unverified] (Korean: [기억·미확인]). Needs research verification (Korean: 리서치 확인 필요).`
- Wrong answer:
  - `[error] (Korean: [오류]) The option in question was removed in the latest version.`
  - Why it is wrong: It made a definitive claim from model memory alone. It classified the item as `'error'` (Korean: `'오류'`) without verification.

## 10. Limitations

- If the search tool itself has no date filter, outdated sources cannot be completely prevented from mixing into search results.
- For frequently changing values such as real-time online store prices, the result can still be `'unverified'` (Korean: `'미확인'`) even when all rules are followed.

## 11. Checklist

- [ ] Did you set the target period to the user-specified period if given, or the month of the question if not?
- [ ] Before searching, did you set today's date and the research period in absolute year-month format? If you build a search tool, does it add them automatically at the start of the prompt?
- [ ] Did you write today's date and the research period at the start of the answer?
- [ ] Did you include the target period's year and month in the search query?
- [ ] Did you write the value reference date and source URL for every changeable value? Did you write both when the source date differs?
- [ ] Did you specify whether a price is an official list price, market selling price, or estimated price?
- [ ] For rules, did you state the effective date, end date (if any), evaluation date, and one of `'in effect'` (Korean: `'적용 중'`), `'scheduled'` (Korean: `'적용 예정'`), or `'ended'` (Korean: `'종료됨'`)?
- [ ] Did you separate out-of-period values and values without a reference date from target-period values?
- [ ] In AI-to-AI review or consultation, did you append `'[memory-unverified]'` (Korean: `'[기억·미확인]'`) to sentences based solely on model memory?
- [ ] Did you label critiques based solely on model memory as `'needs research verification'` (Korean: `'리서치 확인 필요'`) instead of `'error'` (Korean: `'오류'`)?

## Sources

- Menu locations were checked against each company's help pages in December 2026. Screen names can differ by country, plan, and updates.
