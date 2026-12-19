# QA report: remote AI-data jobs tracker

**READY** · 1005 rows delivered (1005 collected) · generated 2026-12-19T15:56:13+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1005 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 994/1005 postings have a country or region |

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
| remote | 79.4% |
| open_to_colombia | 98.9% |
| employment_type | 78.8% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 13.1% |
| english_level | 16.6% |
| pay_usd_hour_max | 0.7% |
| pay_usd_year_max | 2.9% |
| hours_per_week | 10.9% |
| evidence | 38.2% |
| extracted_by | 38.2% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 1.8 s · 4.5 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 152, greenhouse:turing 27, lever:rws 134, workable:huggingface 5, workable:toloka-ai 653
- 1005 postings in 556 families; 380 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 988
- rules found (per distinct description): min_years 130, english_level 34, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 110
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +216 new, -224 closed, ~17 changed
