# QA report: remote AI-data jobs tracker

**READY** · 1276 rows delivered (1276 collected) · generated 2026-12-08T00:33:58+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1276 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1264/1276 postings have a country or region |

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
| employment_type | 82.5% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.6% |
| english_level | 2.7% |
| pay_usd_hour_max | 1.2% |
| pay_usd_year_max | 2.2% |
| hours_per_week | 8.1% |
| evidence | 20.1% |
| extracted_by | 20.1% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.2 s · 3.7 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 14, greenhouse:scaleai 159, greenhouse:turing 31, lever:rws 134, workable:huggingface 9, workable:toloka-ai 910
- 1276 postings in 615 families; 398 distinct descriptions
- open to Colombia: yes 3, unclear 12, no 1261
- rules found (per distinct description): min_years 133, english_level 34, pay_usd_hour_max 6, pay_usd_year_max 24, hours_per_week 103
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +269 new, -290 closed, ~6 changed
