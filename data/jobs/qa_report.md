# QA report: remote AI-data jobs tracker

**READY** · 1240 rows delivered (1240 collected) · generated 2026-12-23T17:55:47+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1240 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1229/1240 postings have a country or region |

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
| remote | 83.1% |
| open_to_colombia | 99.1% |
| employment_type | 64.9% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.0% |
| english_level | 32.8% |
| pay_usd_hour_max | 17.4% |
| pay_usd_year_max | 2.3% |
| hours_per_week | 24.8% |
| evidence | 49.5% |
| extracted_by | 49.5% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 6.5 s · 1.2 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 151, greenhouse:turing 31, lever:rws 124, workable:huggingface 7, workable:toloka-ai 893
- 1240 postings in 556 families; 381 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1223
- rules found (per distinct description): min_years 122, english_level 40, pay_usd_hour_max 12, pay_usd_year_max 25, hours_per_week 105
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +135 new, -97 closed, ~136 changed
