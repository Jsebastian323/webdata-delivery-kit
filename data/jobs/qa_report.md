# QA report: remote AI-data jobs tracker

**READY** · 1207 rows delivered (1207 collected) · generated 2026-12-01T00:07:49+00:00

| Check | Result | Detail |
|---|---|---|
| schema | PASS | 1207 rows valid |
| unique key | PASS | key = key |
| fetch failures | PASS | 0 request(s) failed after retries |
| every board answered | PASS | 8/8 boards |
| no board went silent | PASS | no board dropped to zero |
| evidence is verbatim | PASS | every extracted value quotes its posting |
| location resolved | PASS | 1195/1207 postings have a country or region |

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
| remote | 82.4% |
| open_to_colombia | 99.0% |
| employment_type | 81.9% |
| published | 100.0% |
| family_id | 100.0% |
| description_sha1 | 100.0% |
| min_years | 11.2% |
| english_level | 3.1% |
| pay_usd_hour_max | 1.3% |
| pay_usd_year_max | 2.2% |
| hours_per_week | 8.8% |
| evidence | 21.5% |
| extracted_by | 21.5% |

## Fetch

8 requests · 0 retries · 0 failures · status {200: 8} · 2.1 s · 3.9 req/s

## Notes

- per board: greenhouse:invisibletech 19, greenhouse:labelbox 13, greenhouse:scaleai 157, greenhouse:turing 30, lever:rws 139, workable:huggingface 9, workable:toloka-ai 840
- 1207 postings in 673 families; 396 distinct descriptions
- open to Colombia: yes 2, unclear 12, no 1193
- rules found (per distinct description): min_years 132, english_level 36, pay_usd_hour_max 6, pay_usd_year_max 22, hours_per_week 105
- LLM: off (no OPENROUTER_API_KEY or --no-llm)
- since last snapshot: +107 new, -32 closed, ~4 changed
