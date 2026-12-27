# QA report: remote AI-data jobs tracker

**READY** · 1184 rows delivered (1184 collected) · generated 2026-12-27T17:24:51+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1184 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1173/1184 postings have a country or region |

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
| remote | 82.3% |
| open_to_colombia | 99.1% |
| employment_type | 69.2% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 10.3% |
| english_level | 28.5% |
| pay_usd_hour_max | 12.4% |
| pay_usd_year_max | 2.4% |
| hours_per_week | 20.2% |
| evidence | 45.9% |
| extracted_by | 45.9% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 3.7 s · 2.1 req/s

## Notes

- per board: greenhouse:invisibletech 20, greenhouse:labelbox 14, greenhouse:scaleai 150, greenhouse:turing 31, lever:rws 137, workable:huggingface 7, workable:toloka-ai 825
- 1184 postings in 572 families; 396 distinct descriptions
- open to Colombia: yes 6, unclear 11, no 1167
- rules found (per distinct description): min_years 120, english_level 43, pay_usd_hour_max 15, pay_usd_year_max 25, hours_per_week 108
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +117 new, -186 closed, ~4 changed
