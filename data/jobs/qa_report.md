# QA report: remote AI-data jobs tracker

**READY** · 1142 rows delivered (1142 collected) · generated 2026-12-15T08:43:38+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1142 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1131/1142 postings have a country or region |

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
| remote | 80.6% |
| open_to_colombia | 99.0% |
| employment_type | 80.0% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 12.2% |
| english_level | 16.6% |
| pay_usd_hour_max | 0.6% |
| pay_usd_year_max | 2.5% |
| hours_per_week | 9.5% |
| evidence | 36.2% |
| extracted_by | 36.2% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 4.4 s · 1.8 req/s

## Notes

- per board: greenhouse:invisibletech 18, greenhouse:labelbox 15, greenhouse:scaleai 165, greenhouse:turing 30, lever:rws 131, workable:huggingface 7, workable:toloka-ai 776
- 1142 postings in 565 families; 394 distinct descriptions
- open to Colombia: yes 8, unclear 11, no 1123
- rules found (per distinct description): min_years 137, english_level 35, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +29 new, -84 closed, ~1 changed
