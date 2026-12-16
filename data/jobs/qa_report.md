# QA report: remote AI-data jobs tracker

**READY** · 1202 rows delivered (1202 collected) · generated 2026-12-16T05:04:17+00:00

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
| countries | 99.0% |
| remote | 81.6% |
| open_to_colombia | 99.1% |
| employment_type | 81.0% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 11.6% |
| english_level | 15.8% |
| pay_usd_hour_max | 0.6% |
| pay_usd_year_max | 2.4% |
| hours_per_week | 9.1% |
| evidence | 34.4% |
| extracted_by | 34.4% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.9 s · 2.7 req/s

## Notes

- per board: greenhouse:invisibletech 18, greenhouse:labelbox 15, greenhouse:scaleai 165, greenhouse:turing 30, lever:rws 131, workable:huggingface 7, workable:toloka-ai 836
- 1202 postings in 568 families; 394 distinct descriptions
- open to Colombia: yes 8, unclear 11, no 1183
- rules found (per distinct description): min_years 137, english_level 35, pay_usd_hour_max 6, pay_usd_year_max 25, hours_per_week 109
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +119 new, -59 closed, ~49 changed
