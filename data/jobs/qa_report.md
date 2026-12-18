# QA report: remote AI-data jobs tracker

**READY** · 1013 rows delivered (1013 collected) · generated 2026-12-18T16:49:17+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1013 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1002/1013 postings have a country or region |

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
| countries | 98.8% |
| remote | 79.3% |
| open_to_colombia | 98.9% |
| employment_type | 78.6% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 13.2% |
| english_level | 18.7% |
| pay_usd_hour_max | 0.7% |
| pay_usd_year_max | 2.9% |
| hours_per_week | 10.9% |
| evidence | 40.3% |
| extracted_by | 40.3% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 4.2 s · 1.9 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 15, greenhouse:scaleai 153, greenhouse:turing 29, lever:rws 134, workable:huggingface 5, workable:toloka-ai 657
- 1013 postings in 561 families; 384 distinct descriptions
- open to Colombia: yes 8, unclear 11, no 994
- rules found (per distinct description): min_years 132, english_level 34, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 110
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +174 new, -35 closed, ~7 changed
