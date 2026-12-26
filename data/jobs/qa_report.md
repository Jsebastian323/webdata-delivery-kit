# QA report: remote AI-data jobs tracker

**READY** · 1253 rows delivered (1253 collected) · generated 2026-12-26T16:52:43+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1253 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1242/1253 postings have a country or region |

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
| remote | 83.7% |
| open_to_colombia | 99.1% |
| employment_type | 65.3% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 9.6% |
| english_level | 33.0% |
| pay_usd_hour_max | 17.7% |
| pay_usd_year_max | 2.3% |
| hours_per_week | 25.1% |
| evidence | 49.2% |
| extracted_by | 49.2% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.0 s · 4.0 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 145, greenhouse:turing 31, lever:rws 137, workable:huggingface 7, workable:toloka-ai 899
- 1253 postings in 568 families; 392 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1236
- rules found (per distinct description): min_years 118, english_level 44, pay_usd_hour_max 16, pay_usd_year_max 25, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +84 new, -38 closed, ~82 changed
