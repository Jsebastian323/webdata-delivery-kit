# QA report: remote AI-data jobs tracker

**READY** · 1099 rows delivered (1099 collected) · generated 2026-11-28T18:58:48+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1099 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1087/1099 postings have a country or region |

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
| remote | 80.4% |
| open_to_colombia | 98.9% |
| employment_type | 79.9% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 12.5% |
| english_level | 3.8% |
| pay_usd_hour_max | 1.5% |
| pay_usd_year_max | 2.4% |
| hours_per_week | 9.8% |
| evidence | 24.4% |
| extracted_by | 24.4% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 1.9 s · 4.3 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 13, greenhouse:scaleai 158, greenhouse:turing 31, lever:rws 145, workable:huggingface 9, workable:toloka-ai 724
- 1099 postings in 681 families; 404 distinct descriptions
- open to Colombia: yes 3, unclear 12, no 1084
- rules found (per distinct description): min_years 134, english_level 40, pay_usd_hour_max 6, pay_usd_year_max 22, hours_per_week 107
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +123 new, -0 closed, ~0 changed
