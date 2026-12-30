# QA report: remote AI-data jobs tracker

**READY** · 1208 rows delivered (1208 collected) · generated 2026-12-30T23:08:14+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1208 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1197/1208 postings have a country or region |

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
| remote | 82.6% |
| open_to_colombia | 99.1% |
| employment_type | 66.0% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.0% |
| english_level | 31.3% |
| pay_usd_hour_max | 16.1% |
| pay_usd_year_max | 2.9% |
| hours_per_week | 23.2% |
| evidence | 48.4% |
| extracted_by | 48.4% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 14.5 s · 0.6 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 152, greenhouse:turing 30, lever:rws 112, workable:huggingface 7, workable:toloka-ai 873
- 1208 postings in 553 families; 374 distinct descriptions
- open to Colombia: yes 5, unclear 11, no 1192
- rules found (per distinct description): min_years 119, english_level 37, pay_usd_hour_max 14, pay_usd_year_max 31, hours_per_week 100
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +99 new, -118 closed, ~2 changed
