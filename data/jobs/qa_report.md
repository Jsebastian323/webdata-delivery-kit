# QA report: remote AI-data jobs tracker

**READY** · 1297 rows delivered (1297 collected) · generated 2026-12-06T19:21:03+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1297 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1285/1297 postings have a country or region |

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
| remote | 83.3% |
| open_to_colombia | 99.1% |
| employment_type | 82.7% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.4% |
| english_level | 2.7% |
| pay_usd_hour_max | 1.2% |
| pay_usd_year_max | 2.0% |
| hours_per_week | 7.9% |
| evidence | 19.7% |
| extracted_by | 19.7% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.9 s · 2.8 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 14, greenhouse:scaleai 160, greenhouse:turing 31, lever:rws 134, workable:huggingface 9, workable:toloka-ai 930
- 1297 postings in 615 families; 399 distinct descriptions
- open to Colombia: yes 3, unclear 12, no 1282
- rules found (per distinct description): min_years 133, english_level 34, pay_usd_hour_max 6, pay_usd_year_max 22, hours_per_week 103
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +0 new, -0 closed, ~0 changed
