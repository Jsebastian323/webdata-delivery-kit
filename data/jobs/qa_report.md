# QA report: remote AI-data jobs tracker

**READY** · 1237 rows delivered (1237 collected) · generated 2026-12-24T17:48:13+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1237 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1226/1237 postings have a country or region |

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
| countries | 99.1% |
| remote | 83.5% |
| open_to_colombia | 99.1% |
| employment_type | 64.8% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 9.7% |
| english_level | 33.4% |
| pay_usd_hour_max | 17.9% |
| pay_usd_year_max | 2.3% |
| hours_per_week | 25.4% |
| evidence | 49.8% |
| extracted_by | 49.8% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.5 s · 3.2 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 145, greenhouse:turing 31, lever:rws 125, workable:huggingface 7, workable:toloka-ai 895
- 1237 postings in 556 families; 375 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1220
- rules found (per distinct description): min_years 118, english_level 39, pay_usd_hour_max 11, pay_usd_year_max 25, hours_per_week 104
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +127 new, -130 closed, ~40 changed
