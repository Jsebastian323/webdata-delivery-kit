# QA report: remote AI-data jobs tracker

**READY** · 1043 rows delivered (1043 collected) · generated 2026-12-21T20:17:49+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1043 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1032/1043 postings have a country or region |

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
| countries | 98.9% |
| remote | 80.2% |
| open_to_colombia | 98.9% |
| employment_type | 77.9% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 12.5% |
| english_level | 19.8% |
| pay_usd_hour_max | 2.3% |
| pay_usd_year_max | 2.8% |
| hours_per_week | 12.1% |
| evidence | 40.3% |
| extracted_by | 40.3% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 22.5 s · 0.4 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 150, greenhouse:turing 29, lever:rws 134, workable:huggingface 5, workable:toloka-ai 691
- 1043 postings in 559 families; 384 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1026
- rules found (per distinct description): min_years 128, english_level 38, pay_usd_hour_max 10, pay_usd_year_max 25, hours_per_week 113
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +20 new, -4 closed, ~2 changed
