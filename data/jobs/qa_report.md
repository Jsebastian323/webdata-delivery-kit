# QA report: remote AI-data jobs tracker

**READY** · 1254 rows delivered (1254 collected) · generated 2026-12-28T21:33:22+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1254 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1243/1254 postings have a country or region |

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
| remote | 83.3% |
| open_to_colombia | 99.1% |
| employment_type | 64.8% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 9.8% |
| english_level | 32.6% |
| pay_usd_hour_max | 17.7% |
| pay_usd_year_max | 2.8% |
| hours_per_week | 25.0% |
| evidence | 49.3% |
| extracted_by | 49.3% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.2 s · 3.6 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 151, greenhouse:turing 31, lever:rws 135, workable:huggingface 7, workable:toloka-ai 896
- 1254 postings in 574 families; 396 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1237
- rules found (per distinct description): min_years 121, english_level 44, pay_usd_hour_max 16, pay_usd_year_max 31, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +281 new, -211 closed, ~8 changed
