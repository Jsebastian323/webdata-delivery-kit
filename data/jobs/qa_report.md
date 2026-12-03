# QA report: remote AI-data jobs tracker

**READY** · 1309 rows delivered (1309 collected) · generated 2026-12-03T13:32:45+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1309 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1297/1309 postings have a country or region |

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
| employment_type | 82.9% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.4% |
| english_level | 2.8% |
| pay_usd_hour_max | 1.2% |
| pay_usd_year_max | 1.9% |
| hours_per_week | 8.1% |
| evidence | 19.9% |
| extracted_by | 19.9% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.3 s · 3.5 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 14, greenhouse:scaleai 162, greenhouse:turing 29, lever:rws 137, workable:huggingface 9, workable:toloka-ai 939
- 1309 postings in 634 families; 401 distinct descriptions
- open to Colombia: yes 2, unclear 12, no 1295
- rules found (per distinct description): min_years 134, english_level 36, pay_usd_hour_max 6, pay_usd_year_max 21, hours_per_week 106
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +190 new, -187 closed, ~1 changed
