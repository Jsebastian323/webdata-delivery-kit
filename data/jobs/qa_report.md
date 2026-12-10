# QA report: remote AI-data jobs tracker

**READY** · 1296 rows delivered (1296 collected) · generated 2026-12-10T01:32:47+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1296 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1285/1296 postings have a country or region |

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
| open_to_colombia | 99.2% |
| employment_type | 82.8% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.4% |
| english_level | 7.6% |
| pay_usd_hour_max | 0.8% |
| pay_usd_year_max | 2.2% |
| hours_per_week | 7.9% |
| evidence | 24.2% |
| extracted_by | 24.2% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.2 s · 3.6 req/s

## Notes

- per board: greenhouse:invisibletech 18, greenhouse:labelbox 14, greenhouse:scaleai 161, greenhouse:turing 30, lever:rws 128, workable:huggingface 9, workable:toloka-ai 936
- 1296 postings in 586 families; 393 distinct descriptions
- open to Colombia: yes 5, unclear 11, no 1280
- rules found (per distinct description): min_years 133, english_level 35, pay_usd_hour_max 6, pay_usd_year_max 24, hours_per_week 103
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +250 new, -249 closed, ~3 changed
