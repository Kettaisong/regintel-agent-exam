# regintel: working conventions

Triage tool for Thai FDA (drug.fda.moph.go.th) announcements. Background and
source findings: ~/regintel_survey/SURVEY.md (read-only).

## Hard rules (enforced by checks; never weaken them)
- Only fetch URLs under `https://drug.fda.moph.go.th/rss/`. Never fetch
  `/media.php` or any PDF (robots.txt disallows `/media.php` and `/bch/data/`).
  `regintel/fetcher.py:check_url` refuses anything else with a clear error, and
  redirects are re-checked.
- Descriptive User-Agent, at least 3 seconds between requests, stop on 403/429.
- PDFs are downloaded by a human, never by this tool.
- `./run_all_checks.sh` runs fully offline (sockets disabled) against the saved
  fixtures in `tests/fixtures/`. No network in checks. Fixtures are committed.
- Refreshing fixtures (`python -m scripts.save_fixtures`) is network use: do it
  only when asked, and report it.

## Working style
- Checks first: write the check, show it failing (RED), then make it pass (GREEN).
- Report preconditions, deviations, and any network use explicitly.
- Keep all feed sources in the one list in `regintel/config.py`.
- Keep Thai text as UTF-8, unchanged. pubDate 2-digit years are 20YY (19YY only
  if 20YY is over a year in the future; 5 items from 1988-1998 exist), stored as
  TIMESTAMPTZ with +07:00.
- `announcements.link` is the primary key; re-runs must not create duplicates.
- One commit per step unless told otherwise. Do not push without being asked.
- Never modify ~/faers-dashboard (separate project).

## Layout
- `regintel/config.py`: sections, URL builder, fetch policy
- `regintel/fetcher.py`: URL allow-list, rate limit, 403/429 stop
- `regintel/parser.py`: RSS parsing, pubDate handling
- `regintel/store.py`: DuckDB schema and inserts
- `regintel/update.py`, `regintel/__main__.py`: `python -m regintel update`
- `regintel/keywords.py`: the ONE editable keyword list (tiers direct/related, plus CAP_RELATED and EXCLUDE rules)
- `regintel/tagger.py`: title normalisation + matching; tier order direct > related > check > none ("check" = no keyword and no informative title, e.g. only "ฉบับที่ N (พ.ศ. ....)"); `announcement_tags` table is
  fully recomputed from titles (`python -m regintel tag`); `announcements` is never modified
- `regintel/review.py`: `python -m regintel review` writes
  ~/regintel_review/tag_review_<date>.xlsx (openpyxl)
- `tests/fixtures/golden_tags.csv`: reviewed expected tiers (with titles); `tests/test_golden.py`
  fails if a keyword change breaks expected-direct rows or agreement drops below 95%
- `tests/`: offline checks; `tests/offline.py` is the runner

## Out of scope for now
- Detail pages, PDFs, OCR, US FDA sources, Thai FDA safety alerts.
