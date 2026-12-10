---
description: Summarise the hand-downloaded PDFs in inbox/ into summaries/*.md (orchestrator)
---

Orchestrate summarising of the PDFs in `inbox/`. The summarising rules live in the
`announcement-summariser` subagent (`.claude/agents/announcement-summariser.md`); do not
summarise PDFs yourself. Work only in ~/regintel. Never touch ~/faers-dashboard.

## Hard rules
- Run every Python command as `.venv/bin/python …` from ~/regintel; bare `python` is not
  on PATH. Never use it.
- Never write to the database, never run `.venv/bin/python -m regintel update`, never commit.
- Never fetch anything from the network.
- Never render pages yourself and never hand an agent a render folder: each agent runs
  `.venv/bin/python -m regintel render-pages` on its own PDF, which gives every PDF its own directory.

## Steps
1. List the PDFs in `inbox/`. If there are none, say so and stop.
2. Compute `shasum -a 256` of each PDF. PDFs with identical bytes are the same document and
   would share a render directory: mark all of them `duplicate-link`, do not send them to an
   agent, and leave them in `inbox/`.
3. **Page-count gate, in code, before any agent.** For each remaining PDF run
   `.venv/bin/python -m regintel page-info '<pdf>'` (prints `{"pages": N, "mode": ...}`). The rule:
   12 pages or fewer = `single`; 13 to 40 = `chunked`; more than 40 = `too-long`. Mark every
   `too-long` PDF `too-long` with its page count: no agent, no render, the PDF stays in `inbox/`,
   and it is listed for the user to summarise by hand or split. Never raise the limits yourself
   (`regintel/config.py` holds them); never guess a page count.
4. Invoke `announcement-summariser` once per PDF that passed the gate, at most 3 at a time. Each
   invocation gets exactly ONE PDF path and nothing else to render or read. An agent that returns
   `budget` ran out of its chunk or retry allowance: do not invoke it again for the same PDF.
5. When all have returned, and BEFORE anything is written to `summaries/`: if two or more
   results with status `drafted` resolve to the same link, mark all of them
   `duplicate-link` and promote none of their drafts.
6. For each remaining `drafted` result, check the draft BEFORE promoting it:
   `.venv/bin/python -m regintel check-summary '<draft>' --fix --new`
   (`--fix` only turns Thai digits into Arabic digits; it changes nothing else. `--new` makes
   `format: 2` mandatory, which turns on the stated-only rules for ใครได้รับผลกระทบ and
   สิ่งที่ผู้ประกอบการต้องทำ.) If it still
   exits non-zero, mark it `invalid`, list its ERROR lines in notes, and do not promote it;
   the PDF stays in `inbox/`. WARNING lines do not block; put them in notes.
7. For each draft that passed: if `summaries/<id>.md` exists or another file in
   summaries/ already has that `link`, mark it `exists`. Otherwise copy its `draft` to its
   `summary_file` (`cp -n`), check the copy's `link:` equals the result's link, and mark it
   `written`. Never overwrite or delete a summary file: on any clash, delete neither file
   and report both.
   **Replacement mode** (only when the user names the ids to replace; the agent's prompt then
   carries one extra line `replaces: <id>`, still exactly one PDF): for a `drafted` result whose
   `summary_file` is `summaries/replacements/<id>.md` and whose link matches the live
   `summaries/<id>.md`, run `.venv/bin/python -m regintel stage-replacement '<draft>'` instead of
   `cp -n`. It copies the draft to `summaries/replacements/<id>.md` and leaves `summaries/<id>.md`
   (the approved summary, still live) untouched; it refuses a link that differs from the live
   summary, a draft failing `check-summary --new`, and an already staged replacement. Mark it
   `staged`. The user then runs `.venv/bin/python -m regintel approve <id>`, which swaps the
   replacement in; the old text stays in git history only. A PDF whose result is not `staged`
   stays where it is (a replacement's PDF is already in `done/`).
8. Move only PDFs with status "written" to `done/` (`staged` PDFs are not moved). Everything else (`inconsistent`,
   `duplicate-link`, `invalid`, `ambiguous`, `no_match`, `exists`, `unreadable`, `too-long`,
   `budget`, `escalate`) stays in `inbox/`. `escalate` (text the agent could not read even at 300 dpi, so
   it wrote no draft) is listed for the user with the page and line from its notes.
9. End with a table: PDF → status → pages (rendered/pdfinfo, viewed) → matched title →
   summary file → notes. For `inconsistent`, notes give the page numbers; for `too-long`, the
   page count; for `budget`, the chunks handed out and the notes directory; for
   `duplicate-link`, name the other PDF(s); for `invalid`, the check-summary errors. Then
   remind the user to check each summary against its PDF and run
   `.venv/bin/python -m regintel approve <file-or-id>` for the ones that are correct
   (approve re-runs check-summary and refuses a file that fails it).
   To review a written summary without a person, run `/auto-review <id>` (verifier + fixer + code gate; it
   approves as `reviewed: auto` or escalates; `/auto-review` never replaces a `human` summary).
