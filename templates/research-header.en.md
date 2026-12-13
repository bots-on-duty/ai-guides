# Copy-and-Paste Search & Review Prompt Headers

Korean version: [research-header.md](research-header.md) · By **Bots on Duty** · License: MIT

This document provides templates to copy and prepend to prompts when delegating web search, review, or consultation to an AI.
Fill in the placeholders wrapped in curly braces (slots to replace with actual values) before use.

## Short version (a test before you set it once)

```text
Today is December 13, 2026. (← change this to today's date)
Look for information from this month.
For every number, price, or version, add when the information is from (date) and its source.
Mark older information as "older data". If you cannot find the date, write "not confirmed".
If you answer from memory without searching, mark it "from memory (not confirmed)".
```

For everyday use, [Set it once](always-on.en.md) is recommended. Use the long version below when you want stricter results, or when a small AI model must follow the rules exactly.

## Placeholder Descriptions

- `{Today YYYY-MM-DD}`: Today's date when asking the question (e.g., `2026-12-13`)
- `{Target Period}`: The target period (e.g., `December 2026`, or `July to December 2026` for multiple months)
- `{Target YYYY-MM}`: Numeric format of the target period (e.g., `2026-12`, or `2026-07~2026-12` for multiple months)
- `{Period Type}`: `user-specified period` if the user specified a period; `month of the question` if not

How to set the target period: If the user specifies a period (month, quarter, year, "last 6 months," etc.), convert it into years and months. If not, use the month of the question.

## 1. Search & Research Prompt Header

Copy the block below and prepend it to your question.

```text
[Research Criteria]
- Today: {Today YYYY-MM-DD}. Target period: {Target Period} ({Period Type}).
- When searching for values that change, you must include '{Target Period}' or '{Target YYYY-MM}' in the search query. You must not search using only words like "recent" or "nowadays."

[Answer Rules]
1. Not only for prices, but for all changeable data (versions, tool options, official documentation contents, service features, fees, policies, laws, schedules, statistics, organizational status, personnel status, ongoing event status), you must attach the value reference date (the time the value actually applies to) and the source URL. If the source date (published or updated date) differs from the value reference date, you must write both. For prices, the reference date is the date checked; for statistics, it is the collection period.
2. For prices, you must include the price type (official list price / market selling price / estimated price).
3. Non-rule values (not laws, systems, pricing revisions, or schedules; hereafter "rules"): If the value reference date is within {Target Period}, use it as the value for {Target Period}. You must not do so if only the source date is within {Target Period}.
4. Non-rule values: If the value reference date is outside {Target Period}, list it separately as 'out-of-period reference (reference date)' (Korean: '기간 외 참고(기준 시점)'). If no value for {Target Period} is found, you must also write '{Target Period} value unverified' (Korean: '{조사 연월} 값 미확인'). Keep rarely changing values such as official list price, launch price, or fixed specifications as reference.
5. For rules, you must state the effective date and, if any, the end date. The evaluation date is today ({Today YYYY-MM-DD}) if today is within {Target Period}, the last day of {Target Period} if it is in the past, or the first day of {Target Period} if it is in the future. State the status on the evaluation date as one of 'in effect' (Korean: '적용 중'), 'scheduled (effective date)' (Korean: '적용 예정(시행일)'), or 'ended (end date)' (Korean: '종료됨(종료일)'). Even if the effective date is earlier than {Target Period}, it is 'in effect' (Korean: '적용 중') if it applies on the evaluation date. If it started or ended within {Target Period}, include that date.
6. If the value reference date cannot be found, write 'unverified (no reference date)' (Korean: '미확인(기준 시점 없음)'). You must not use a value with no reference date as the value for {Target Period}.
7. For frequently changing data such as prices, fees, latest versions, policies, and tool options, you must not stop searching even if you find a value similar to model memory. You must run at least one more search for price hikes, shortages, or change news in {Target Period}.
8. If a value cannot be determined even from {Target Period} sources, such as real-time online store prices, you must not estimate it. You must state the site name and search keywords for the user to check directly.
```

## 2. AI-to-AI Review & Consultation Prompt Header

Copy the block below and prepend it to your prompt when requesting a review or consultation from another AI.

```text
[External Facts]
1. If you state a changeable fact not present in the provided materials or question (tool options, versions, specifications, fees, prices, laws, release status, etc.) from model memory alone, you must not state it as fact. You must append '[memory-unverified]' (Korean: '[기억·미확인]') to the end of any sentence based solely on model memory.
2. If your basis is solely model memory, you must not report the review critique as '[error]' (Korean: '[오류]'). For any critique based solely on model memory, you must write 'needs research verification' (Korean: '리서치 확인 필요').
```
