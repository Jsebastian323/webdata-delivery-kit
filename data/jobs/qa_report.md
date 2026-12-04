# QA report: remote AI-data jobs tracker

**READY** · 1299 rows delivered (1299 collected) · generated 2026-12-04T19:44:51+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1299 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1287/1299 postings have a country or region |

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
| countries | 99.0% |
| remote | 83.1% |
| open_to_colombia | 99.1% |
| employment_type | 82.6% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.5% |
| english_level | 2.7% |
| pay_usd_hour_max | 1.2% |
| pay_usd_year_max | 2.0% |
| hours_per_week | 7.9% |
| evidence | 19.8% |
| extracted_by | 19.8% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.5 s · 3.3 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 14, greenhouse:scaleai 162, greenhouse:turing 31, lever:rws 134, workable:huggingface 9, workable:toloka-ai 930
- 1299 postings in 617 families; 401 distinct descriptions
- open to Colombia: yes 3, unclear 12, no 1284
- rules found (per distinct description): min_years 134, english_level 34, pay_usd_hour_max 6, pay_usd_year_max 22, hours_per_week 103
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +229 new, -239 closed, ~5 changed
