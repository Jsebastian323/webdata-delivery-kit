# QA report: remote AI-data jobs tracker

**READY** · 1197 rows delivered (1197 collected) · generated 2026-12-13T02:59:11+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1197 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1186/1197 postings have a country or region |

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
| remote | 81.8% |
| open_to_colombia | 99.1% |
| employment_type | 81.2% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 11.4% |
| english_level | 15.9% |
| pay_usd_hour_max | 0.6% |
| pay_usd_year_max | 2.4% |
| hours_per_week | 9.1% |
| evidence | 34.3% |
| extracted_by | 34.3% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.2 s · 3.7 req/s

## Notes

- per board: greenhouse:invisibletech 18, greenhouse:labelbox 15, greenhouse:scaleai 162, greenhouse:turing 30, lever:rws 131, workable:huggingface 7, workable:toloka-ai 834
- 1197 postings in 561 families; 391 distinct descriptions
- open to Colombia: yes 8, unclear 11, no 1178
- rules found (per distinct description): min_years 134, english_level 35, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +64 new, -133 closed, ~0 changed
