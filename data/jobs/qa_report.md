# QA report: remote AI-data jobs tracker

**READY** · 1027 rows delivered (1027 collected) · generated 2026-12-20T16:11:59+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1027 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1016/1027 postings have a country or region |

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
| remote | 79.8% |
| open_to_colombia | 98.9% |
| employment_type | 79.3% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 12.9% |
| english_level | 18.4% |
| pay_usd_hour_max | 0.7% |
| pay_usd_year_max | 2.8% |
| hours_per_week | 10.7% |
| evidence | 39.5% |
| extracted_by | 39.5% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 5.9 s · 1.4 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 152, greenhouse:turing 27, lever:rws 134, workable:huggingface 5, workable:toloka-ai 675
- 1027 postings in 556 families; 380 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1010
- rules found (per distinct description): min_years 130, english_level 34, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 110
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +134 new, -112 closed, ~2 changed
