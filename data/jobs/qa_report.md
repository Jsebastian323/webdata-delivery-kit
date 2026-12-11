# QA report: remote AI-data jobs tracker

**READY** · 1301 rows delivered (1301 collected) · generated 2026-12-11T04:27:50+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1301 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1290/1301 postings have a country or region |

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
| remote | 83.4% |
| open_to_colombia | 99.2% |
| employment_type | 82.9% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.4% |
| english_level | 12.0% |
| pay_usd_hour_max | 0.8% |
| pay_usd_year_max | 2.2% |
| hours_per_week | 8.4% |
| evidence | 29.1% |
| extracted_by | 29.1% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 1.7 s · 4.8 req/s

## Notes

- per board: greenhouse:invisibletech 18, greenhouse:labelbox 14, greenhouse:scaleai 161, greenhouse:turing 30, lever:rws 131, workable:huggingface 9, workable:toloka-ai 938
- 1301 postings in 594 families; 396 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1284
- rules found (per distinct description): min_years 133, english_level 35, pay_usd_hour_max 6, pay_usd_year_max 24, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +97 new, -92 closed, ~0 changed
