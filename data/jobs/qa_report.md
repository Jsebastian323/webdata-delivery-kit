# QA report: remote AI-data jobs tracker

**READY** · 878 rows delivered (878 collected) · generated 2026-12-16T20:19:28+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 878 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 867/878 postings have a country or region |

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
| countries | 98.6% |
| remote | 74.8% |
| open_to_colombia | 98.7% |
| employment_type | 74.0% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 15.7% |
| english_level | 21.6% |
| pay_usd_hour_max | 0.8% |
| pay_usd_year_max | 3.3% |
| hours_per_week | 12.4% |
| evidence | 46.9% |
| extracted_by | 46.9% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 1.6 s · 4.9 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 15, greenhouse:scaleai 164, greenhouse:turing 30, lever:rws 131, workable:huggingface 7, workable:toloka-ai 512
- 878 postings in 563 families; 392 distinct descriptions
- open to Colombia: yes 8, unclear 11, no 859
- rules found (per distinct description): min_years 136, english_level 35, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +77 new, -401 closed, ~25 changed
