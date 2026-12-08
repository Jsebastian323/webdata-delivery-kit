# QA report: remote AI-data jobs tracker

**READY** · 1295 rows delivered (1295 collected) · generated 2026-12-08T22:27:06+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1295 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1284/1295 postings have a country or region |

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
| remote | 83.2% |
| open_to_colombia | 99.2% |
| employment_type | 82.7% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.3% |
| english_level | 6.4% |
| pay_usd_hour_max | 0.8% |
| pay_usd_year_max | 2.2% |
| hours_per_week | 8.0% |
| evidence | 23.0% |
| extracted_by | 23.0% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.5 s · 3.1 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 14, greenhouse:scaleai 161, greenhouse:turing 30, lever:rws 142, workable:huggingface 9, workable:toloka-ai 920
- 1295 postings in 595 families; 408 distinct descriptions
- open to Colombia: yes 4, unclear 11, no 1280
- rules found (per distinct description): min_years 132, english_level 35, pay_usd_hour_max 6, pay_usd_year_max 24, hours_per_week 103
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +184 new, -165 closed, ~2 changed
