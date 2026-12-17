# QA report: remote AI-data jobs tracker

**READY** · 874 rows delivered (874 collected) · generated 2026-12-17T17:14:21+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 874 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 863/874 postings have a country or region |

## Field fill rates

| Field | Filled |
|---|---|
| key | 100.0% |
| source | 100.0% |
| company | 100.0% |
| posting_id | 100.0% |
| title | 100.0% |
| url | 100.0% |
| location | 100.0% |
| countries | 98.5% |
| remote | 75.2% |
| open_to_colombia | 98.7% |
| employment_type | 74.3% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 15.4% |
| english_level | 21.6% |
| pay_usd_hour_max | 0.8% |
| pay_usd_year_max | 3.3% |
| hours_per_week | 12.5% |
| evidence | 46.8% |
| extracted_by | 46.8% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 1.6 s · 5.1 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 15, greenhouse:scaleai 160, greenhouse:turing 30, lever:rws 131, workable:huggingface 7, workable:toloka-ai 511
- 874 postings in 560 families; 389 distinct descriptions
- open to Colombia: yes 9, unclear 11, no 854
- rules found (per distinct description): min_years 133, english_level 34, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +34 new, -38 closed, ~18 changed
