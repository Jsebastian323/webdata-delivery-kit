# QA report: remote AI-data jobs tracker

**READY** · 1227 rows delivered (1227 collected) · generated 2026-12-29T18:54:26+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1227 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1216/1227 postings have a country or region |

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
| remote | 82.9% |
| open_to_colombia | 99.1% |
| employment_type | 66.5% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.0% |
| english_level | 31.2% |
| pay_usd_hour_max | 15.8% |
| pay_usd_year_max | 2.9% |
| hours_per_week | 23.3% |
| evidence | 48.3% |
| extracted_by | 48.3% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.8 s · 2.9 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 151, greenhouse:turing 31, lever:rws 135, workable:huggingface 7, workable:toloka-ai 869
- 1227 postings in 569 families; 394 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1210
- rules found (per distinct description): min_years 121, english_level 42, pay_usd_hour_max 14, pay_usd_year_max 32, hours_per_week 107
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +194 new, -221 closed, ~2 changed
