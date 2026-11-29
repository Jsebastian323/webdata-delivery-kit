# QA report: remote AI-data jobs tracker

**READY** · 1132 rows delivered (1132 collected) · generated 2026-11-29T19:21:32+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1132 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1120/1132 postings have a country or region |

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
| remote | 81.0% |
| open_to_colombia | 98.9% |
| employment_type | 80.5% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 12.1% |
| english_level | 3.7% |
| pay_usd_hour_max | 1.4% |
| pay_usd_year_max | 2.3% |
| hours_per_week | 9.5% |
| evidence | 23.7% |
| extracted_by | 23.7% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.0 s · 4.1 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 13, greenhouse:scaleai 158, greenhouse:turing 31, lever:rws 145, workable:huggingface 9, workable:toloka-ai 757
- 1132 postings in 680 families; 404 distinct descriptions
- open to Colombia: yes 3, unclear 12, no 1117
- rules found (per distinct description): min_years 134, english_level 40, pay_usd_hour_max 6, pay_usd_year_max 22, hours_per_week 107
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +198 new, -165 closed, ~1 changed
