# QA report: remote AI-data jobs tracker

**READY** · 1202 rows delivered (1202 collected) · generated 2026-12-22T17:59:43+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1202 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1191/1202 postings have a country or region |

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
| remote | 82.7% |
| open_to_colombia | 99.1% |
| employment_type | 67.5% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.8% |
| english_level | 30.4% |
| pay_usd_hour_max | 14.5% |
| pay_usd_year_max | 2.4% |
| hours_per_week | 22.8% |
| evidence | 48.1% |
| extracted_by | 48.1% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.4 s · 3.3 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 150, greenhouse:turing 30, lever:rws 132, workable:huggingface 5, workable:toloka-ai 851
- 1202 postings in 559 families; 384 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1185
- rules found (per distinct description): min_years 128, english_level 39, pay_usd_hour_max 10, pay_usd_year_max 25, hours_per_week 111
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +161 new, -2 closed, ~154 changed
