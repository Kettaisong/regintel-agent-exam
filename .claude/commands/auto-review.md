---
description: Review one drafted summary against its PDF without a person (usage /auto-review <id>)
argument-hint: <id>
---

Review the summary `$ARGUMENTS` (a drafted summary with `reviewed: false`) against its source PDF:
checks, an independent verifier, a fixer for evidenced findings only, at most 2 rounds. If all
checks pass, mark it `reviewed: auto`, approve and commit (no push); otherwise put it in the
escalation queue with a short reason. The code decides; you only run the steps and relay results.
Work only in ~/regintel. Never touch ~/faers-dashboard.

## Hard rules
- Run every Python command as `.venv/bin/python …`; bare `python` is not on PATH.
- Never fetch anything from the network (CLAUDE.md allows `/rss/` only). PDFs are downloaded by a
  human, never by you: use the PDF already in `done/` or `inbox/`.
- Never push. Never run `approve` without `--auto` (that is the user's approval), never run
  `update`, never write to the database, never change `reviewed: human` files, never touch a file
  outside this repository.
- You never edit the summary yourself: only the `summary-fixer` agent does, only on evidenced
  findings, and you check its edit with `review-fix-check` before keeping it.
- You never decide a pass: `regintel approve --auto` re-runs the checks on the exact bytes and
  refuses anything the gate does not pass. A refusal is an escalation, not something to work around.
- Verifier and fixer agents are invoked one at a time; each gets the paths it needs and nothing else.

> `.venv/bin/python -m regintel run-inbox` runs this whole procedure, and the summariser before it, in code for every new PDF in `inbox/`
> (headless agents). A PDF of more than `config.LONG_DOC_PAGES` pages always escalates ("long document: human review").

## Steps
1. **Locate.** The summary is `summaries/replacements/$ARGUMENTS.md` if it exists (a replacement),
   else `summaries/$ARGUMENTS.md`. It must say `reviewed: false`; otherwise say so and stop. Take
   `source_pdf` from its front matter and find that exact file name in `done/`, then `inbox/`
   (quote paths: names contain colons and spaces). Not found: stop and say where you looked.
   If the live `summaries/$ARGUMENTS.md` is `reviewed: human` and this is a replacement, stop:
   auto approval never replaces a human-reviewed summary (the user reviews it with
   `/review-replacement`).
2. **Prepare.** `.venv/bin/python -m regintel render-pages '<pdf>'` (prints the render `dir`; it has
   300 dpi crops) and `.venv/bin/python -m regintel pdf-text '<pdf>' > /dev/null` (warms the OCR
   cache; this can take a minute). Note `date +%s` for timing.
3. **Round r = 1, 2.**
   a. Snapshot what the verifier is about to see: `cp '<summary>' '<dir>/round-<r>.md'`. Then
      `.venv/bin/python -m regintel check-summary '<summary>' --new --pdf '<pdf>'` and keep its output.
   b. Invoke `summary-verifier` with `summary`, `pdf`, `dir`, the check output, and (round 2 only)
      `lines`: the line numbers printed by `.venv/bin/python -m regintel review-diff
      '<dir>/round-1.md' '<summary>'`. Save its JSON reply to `<dir>/verifier-<r>.json`, then `.venv/bin/python -m regintel review-normalise '<dir>/verifier-<r>.json' --dir '<dir>'` (rewrites stray crop-path prefixes such as `S/` to the real files; do the same for the gap-fill and re-read replies).
   c. `.venv/bin/python -m regintel review-findings '<summary>' '<dir>/verifier-<r>.json' --pdf '<pdf>'
      [--require-coverage]` (add `--require-coverage` in round 1) prints `{"kept": [...], "dropped": [...],
      "coverage": {...}}`: findings without a ข้อ, a PDF page, a crop of that page and a quote that is on
      that page are dropped by code; coverage items without their own crop or quote are rejected; an
      item mapped to "none" becomes a kept `omission` finding on the bullet citing its clause; round 1
      also lists `missing_clauses` (cited ข้อ with no accepted item) and `enumeration_gaps` (list items of a
      clause's OCR text that no coverage item quotes). A fixer cannot supply coverage. Never re-add a dropped finding.
   c2. **Gap-fill (round 1 only; at most one gap-fill per review).** If c listed `missing_clauses` or
      `enumeration_gaps`: `.venv/bin/python -m regintel review-gaps '<summary>' '<dir>/verifier-1.json' --pdf '<pdf>'
      > '<dir>/gaps-1.json'`. If that list is not empty: `cp '<dir>/verifier-1.json' '<dir>/verifier-1.main.json'`,
      invoke `summary-verifier` in gap-fill mode with `summary`, `pdf`, `dir` and `gaps` = `<dir>/gaps-1.json`
      (it opens the crop of each gap's strip and returns coverage items for those clauses only), save its reply
      to `<dir>/gapfill-1.json`, then `.venv/bin/python -m regintel review-merge '<dir>/verifier-1.main.json'
      '<dir>/gapfill-1.json' '<dir>/gaps-1.json' --out '<dir>/verifier-1.json'` and run c again on the merged
      file. Never a second gap-fill: gaps that remain are **advisory** (listed in the report, and the summary joins the
      spotcheck queue); they do not stop an approval. `missing_clauses` still do.
   c3. **Re-read (at most one per review).** `.venv/bin/python -m regintel review-rereads '<summary>'
      '<dir>/verifier-<r>.json' --pdf '<pdf>' > '<dir>/rereads-<r>.json'`. If the list is not empty (a date or number read that
      shows only part of its value, e.g. the day alone; a conflicting read is not re-read): `cp '<dir>/verifier-<r>.json'
      '<dir>/verifier-<r>.main.json'`, invoke `summary-verifier` in re-read mode with `summary`, `pdf`, `dir` and
      `rereads`, save its reply to `<dir>/reread-<r>.json`, then `.venv/bin/python -m regintel review-merge-reads
      '<dir>/verifier-<r>.main.json' '<dir>/reread-<r>.json' '<dir>/rereads-<r>.json' --out '<dir>/verifier-<r>.json'`.
      Never a second re-read: a read that still shows only part is an escalation ("show only part of it").
   d. If `review-findings` printed `"fixer_needed": true` (a kept finding that is not a gate-derived coverage omission)
      or there are check ERRORs, and r < 2 (gate-derived omissions alone are advisory: skip the fixer): invoke `summary-fixer` with `summary`,
      `pdf`, `dir`, the kept findings and the ERROR lines; then
      `.venv/bin/python -m regintel review-fix-check '<dir>/round-<r>.md' '<summary>' --pdf '<pdf>' --lines
      <the lines of the kept findings and of the ERRORs, comma-separated>` (a DOC_INFO_FORMAT ERROR opens the
      whole ข้อมูลเอกสาร section to the fixer). Exit 1 (an edit outside
      the evidenced lines): restore the file with `cp '<dir>/round-<r>.md' '<summary>'` and go on to
      round r+1 without that fix. Then round r+1. If there is nothing to fix, stop the rounds.
4. **Report and gate.**
   `.venv/bin/python -m regintel review-report '<summary>' --pdf '<pdf>' --verifier '<dir>/verifier-1.json'
   --snapshot '<dir>/round-1.md' [--verifier '<dir>/verifier-2.json' --snapshot '<dir>/round-2.md']
   --out summaries/review/$ARGUMENTS.json` (one `--snapshot` per `--verifier`, in the same order; the
   last snapshot must be the text of the summary as it stands now).
   Then `.venv/bin/python -m regintel approve $ARGUMENTS --auto --pdf '<pdf>'`.
   - Exit 0: it set `reviewed: auto` (and swapped a replacement in). Commit only these files, with no
     push: `git add summaries/$ARGUMENTS.md summaries/review/$ARGUMENTS.json`, then
     `git commit -m "chore(summaries): auto-review $ARGUMENTS"` with the Co-Authored-By line the
     session gives. Then run `.venv/bin/python -m regintel spotcheck` and print this summary's entry
     if it is among the first 10 or has advisory items: its least-sure lines (0-5) with their crop paths and the
     advisory counts.
   - Exit 1: the gate refused; the error line is the reason. Escalate:
     `.venv/bin/python -m regintel escalate '<summary>' --reason '<that reason>' --move`
     (the escalated copy is in `summaries/escalated/`; commit nothing).
5. **Answer** in one table: id → auto | escalated, rounds used, findings kept/dropped, fixer edits,
   reason (if escalated), seconds elapsed. Never claim a pass the gate did not give.
