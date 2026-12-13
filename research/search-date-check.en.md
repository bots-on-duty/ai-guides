# Preventing Outdated Sources from Mixing into AI Search Results

Korean version: [search-date-check.md](search-date-check.md) · By **Bots on Duty** · License: MIT

## 30-second summary

- **Problem:** When an AI searches the web, it sometimes gives you **old information as if it were current**. This happens with prices, versions, laws, and statistics.
- **What happened to us:** We asked for a graphics card price. The AI said KRW 4–6 million. The real price was about KRW 11 million.
- **Fix:** **Add the text below once** to your AI's memory or custom instructions. How: [Set it once](../templates/always-on.en.md). To test it first, paste the same text once at the start of a question.

```text
When you answer, please follow these rules.
1. First check today's date. If I do not name a period, look for information from this month. If you do not know today's date, ask me.
2. For every number, price, or version, add when the information is from (date) and its source.
3. Mark older information as "older data". If you cannot find the date, write "not confirmed".
4. If you answer from memory without searching, mark it "from memory (not confirmed)".
```

- **What we saw:** In a small test where a similar rule text with today's date was pasted before the question (a few questions, a few runs each), the AI added a date to each value about twice as often, so older data became easier to tell apart. We did not measure the effect separately when the text is saved in memory or custom instructions. It does not always prevent wrong answers. Double-check important values yourself.

You can add it to AIs that support memory or custom instructions, such as ChatGPT, Gemini, and Claude. Results may differ by AI.

---

Below are the detailed rules, for readers who want more and for AI models that follow this document directly.

## 1. Problem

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

## 2. Real Case (December 2026)

In December 2026, a user asked for the domestic price of a high-end graphics card.

- First answer before applying the rules: Reported KRW 4 million to KRW 6 million from 2025 to early 2026 sources as if it were the current price.
- Second answer before applying the rules: Reported prices in the KRW 7 million range even after adding the year and month to the search query.
- Value checked directly by the user: The domestic online store price was about KRW 11 million.
- Answer after applying the rules:
  1. Stated `'December 2026 value unverified'` (Korean: `'2026년 12월 값 미확인'`) first.
  2. Listed the October to November 2026 market selling price of KRW 10.8 million to KRW 11.9 million separately as `'out-of-period reference (reference date: October to November 2026)'` (Korean: `'기간 외 참고(기준 시점: 2026년 10~11월)'`).
  3. Provided the site and search keywords for the user to check directly.

## 3. Causes (Observed Phenomena and Estimates from the Case)

Below are the phenomena observed in this case and the causes estimated from them. They are not confirmed to apply identically to all tools.

1. Observation: Source dates were missing from search summaries. Estimate: Dates were dropped during summarization, or the search index (the process of collecting web documents into a search list) was delayed.
2. Observation: The AI stopped searching after finding a number close to the launch-era price. Estimate: It stopped when a number matched model memory (knowledge the model learned up to its training cutoff).
3. Observation: Outdated sources still mixed in even with a verbal rule saying "use recent sources." Estimate: A verbal rule alone cannot make the search tool filter by time period.

## 4. Solution 1: Rules for the Searching Side

An AI model performing a search must follow the rules below.

1. Set the target period first.
   - If the user specifies a period (a specific month, quarter, year, "last 6 months," etc.), convert that period into years and months and use it as the target period. Example: "last 6 months" in December 2026 is July to December 2026.
   - If the user does not specify a period, set the month of the question as the target period.
2. You must automatically prepend today's date and the target period in absolute year-month format (e.g., `December 2026`, `2026-12`) to the start of the prompt. You must not use only relative words like "recent" or "nowadays."
3. When searching for values that change, you must include the target period's year and month in the search query. You must not search using only words like "recent" or "nowadays."
4. For every value from data that changes, you must attach the value reference date and the source URL (webpage URL). If the source date differs from the value reference date, you must write both. For prices, the value reference date is the date the price was checked. For statistics, the value reference date is the collection period.
5. For prices, you must include the price type (official list price: price set by the manufacturer; market selling price: price actually sold in the market; estimated price: expected price). You must not mix official list prices and market selling prices.
6. For laws, systems, pricing revisions, and schedules (hereafter "rules"), you must state the effective date (the date application begins) and, if any, the end date (the date of repeal or expiration). You must also set one evaluation date and state the status on that date.
   - Evaluation date: Today if today falls within the target period. The last day of the target period if the target period is in the past. The first day of the target period if the target period is in the future.
   - `'in effect'` (Korean: `'적용 중'`): In effect on the evaluation date. Even if the effective date is earlier than the target period, it is `'in effect'` (Korean: `'적용 중'`) if it applies on the evaluation date.
   - `'scheduled (effective date)'` (Korean: `'적용 예정(시행일)'`): Starts after the evaluation date.
   - `'ended (end date)'` (Korean: `'종료됨(종료일)'`): Repealed or expired on or before the evaluation date. Even if it ended within the target period, it is `'ended'` (Korean: `'종료됨'`).
   - If it started or ended within the target period, you must write that date next to the status.
7. Classify non-rule values by their value reference date as follows:
   - If the value reference date is within the target period, use it as the value for the target period.
   - If the value reference date is outside the target period, list it separately as `'out-of-period reference (reference date)'` (Korean: `'기간 외 참고(기준 시점)'`). If no value for the target period is found, you must also write `'(target period) value unverified'` (Korean: `'(조사 기간) 값 미확인'`). Keep rarely changing values such as official list price, launch price, or fixed specifications as reference.
   - If the value reference date cannot be found, write `'unverified (no reference date)'` (Korean: `'미확인(기준 시점 없음)'`). You must not use a value with no reference date as a current value.
8. For frequently changing data such as prices, fees, latest versions, policies, and tool options, you must not stop searching even if you find a value similar to model memory. You must run at least one more search for price hikes, shortages, or change news during the target period. However, additional searches are not required for unchanging fixed specifications.
9. If a value cannot be determined even from target-period sources, such as real-time online store prices, you must not estimate the value. You must provide the site name and search keywords for the user to check directly.

## 5. Solution 2: Rules for AI-to-AI Review and Consultation

When an AI model answers facts not present in the question or provided materials without searching, it relies on information up to its training cutoff. An AI model reviewing or advising on another AI's output must follow the rules below.

1. If you state a changeable fact not present in the question or provided materials (tool options, versions, specifications, fees, prices, laws, release status, etc.) from model memory alone, you must not state it as fact. You must append `'[memory-unverified]'` (Korean: `'[기억·미확인]'`) to the end of any sentence based solely on model memory.
2. If a critique is based solely on model memory, you must not report it as `'error'` (Korean: `'오류'`) in the review result. For any critique based solely on model memory, you must write `'needs research verification'` (Korean: `'리서치 확인 필요'`).
3. The AI receiving the review or consultation result must not accept claims tagged with `'[memory-unverified]'` (Korean: `'[기억·미확인]'`) or `'needs research verification'` (Korean: `'리서치 확인 필요'`) as fact. If the claim changes the final result, you must verify it by searching before applying it.

## 6. Acceptance Criteria for the Receiving Side

The AI and user producing the final answer from search or review results must follow the criteria below.

1. Non-rule values: If the value reference date is within the target period, accept it as the target-period value. If the value reference date is outside the target period or missing, you must not accept it as the target-period value. You must not accept a value based only on its source date being within the target period.
2. Rules (laws, systems, pricing revisions, schedules): Even if the effective date is outside the target period, use it as an active value if its status on the evaluation date is `'in effect'` (Korean: `'적용 중'`). List `'scheduled'` (Korean: `'적용 예정'`) and `'ended'` (Korean: `'종료됨'`) separately with their dates.
3. If a figure mixes official list price and market selling price, you must treat it as `'unverified'` (Korean: `'미확인'`) and must not use it.
4. If the user has a directly verified value and its target, conditions, and time match the question, prioritize the user's directly verified value over AI search results. If any of the target, conditions, or time differs, list it only as reference. When using a user-verified value, you must include the verification date, target, and conditions.

## 7. Examples

### Example 1: Price Search

- Input: `Tell me the December 2026 domestic market selling price of a high-end graphics card.`
- Correct answer:
  - `'December 2026 value unverified'` (Korean: `'2026년 12월 값 미확인'`).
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

## 8. Limitations

- If the search tool itself has no date filter, outdated sources cannot be completely prevented from mixing into search results.
- For frequently changing values such as real-time online store prices, the result can still be `'unverified'` (Korean: `'미확인'`) even when all rules are followed.

## 9. Checklist

- [ ] Did you set the target period to the user-specified period if given, or the month of the question if not?
- [ ] Did you write today's date and the target period in absolute year-month format at the start of the prompt?
- [ ] Did you include the target period's year and month in the search query?
- [ ] Did you write the value reference date and source URL for every changeable value? Did you write both when the source date differs?
- [ ] Did you specify whether a price is an official list price, market selling price, or estimated price?
- [ ] For rules, did you state the effective date, end date (if any), evaluation date, and one of `'in effect'` (Korean: `'적용 중'`), `'scheduled'` (Korean: `'적용 예정'`), or `'ended'` (Korean: `'종료됨'`)?
- [ ] Did you separate out-of-period values and values without a reference date from target-period values?
- [ ] In AI-to-AI review or consultation, did you append `'[memory-unverified]'` (Korean: `'[기억·미확인]'`) to sentences based solely on model memory?
- [ ] Did you label critiques based solely on model memory as `'needs research verification'` (Korean: `'리서치 확인 필요'`) instead of `'error'` (Korean: `'오류'`)?
