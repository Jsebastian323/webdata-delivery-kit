# QA report: remote AI-data jobs tracker

**READY** · 1306 rows delivered (1306 collected) · generated 2026-12-02T09:05:26+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1306 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1294/1306 postings have a country or region |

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
| remote | 83.4% |
| open_to_colombia | 99.1% |
| employment_type | 82.9% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.3% |
| english_level | 2.9% |
| pay_usd_hour_max | 1.2% |
| pay_usd_year_max | 2.0% |
| hours_per_week | 8.1% |
| evidence | 19.9% |
| extracted_by | 19.9% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 15.5 s · 0.5 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 14, greenhouse:scaleai 160, greenhouse:turing 30, lever:rws 137, workable:huggingface 9, workable:toloka-ai 937
- 1306 postings in 634 families; 400 distinct descriptions
- open to Colombia: yes 2, unclear 12, no 1292
- rules found (per distinct description): min_years 133, english_level 37, pay_usd_hour_max 6, pay_usd_year_max 22, hours_per_week 106
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +162 new, -63 closed, ~17 changed
