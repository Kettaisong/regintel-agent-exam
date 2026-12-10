---
description: Review one staged replacement summary against its source PDF before approval (usage /review-replacement <id>)
argument-hint: <id>
---

Review the staged summary `summaries/replacements/$ARGUMENTS.md` against its source PDF,
before the user approves it. Work only in ~/regintel. Never touch ~/faers-dashboard.

## Hard rules
- Never fetch anything from the network (CLAUDE.md allows `/rss/` only). Never fetch
  `/media.php` or any PDF.
- Never run `regintel approve` (or `stage-replacement`), never commit, never write to the
  database.
- Edit only `summaries/replacements/$ARGUMENTS.md`, and only after the user confirms which
  findings to apply. No other file changes (the live `summaries/$ARGUMENTS.md`, the agent
  prompt, and `.claude/` stay untouched). The only other writes allowed are the pre-edit
  snapshot `/tmp/$ARGUMENTS.before.md` described in section 5, and the page renders and
  crops described in section 2, which go in the session scratchpad directory, never in the
  repo.
- Run Python as `.venv/bin/python …`; bare `python` is not on PATH.
- Thai text stays UTF-8 and unchanged except where a confirmed edit replaces it.

## 1. Locate the inputs
- If `$ARGUMENTS` is empty, or `summaries/replacements/$ARGUMENTS.md` does not exist, say so
  and stop.
- Read `summaries/replacements/$ARGUMENTS.md` in full. Take `source_pdf` from its frontmatter.
- Find the PDF by that exact file name, looking in `done/` first, then `inbox/`, then any
  other place the pipeline keeps PDFs (check `regintel/config.py`, `scripts/` and
  `.claude/commands/summarise-inbox.md` if neither holds it). File names contain colons and
  spaces: quote every path.
- If the PDF cannot be found locally, STOP and tell the user which name you looked for and
  where. Do not search the web, do not substitute another PDF.
- Read the live `summaries/$ARGUMENTS.md` only if the user asks for a comparison.

## 2. Read the PDF
Read the whole PDF, every page, including attachments (ภาคผนวก / เอกสารแนบ). Use
`pdftotext -layout '<pdf>' -` for the text when it is clean. The Read tool's default page
rendering is too coarse for Thai small print and caused misreads (wrong words, digits,
sub-item numbers), so:
- **Always render pages at 300 dpi** whenever you compare wording, numbers, dates or
  citations against the PDF, and whenever text extraction is empty or garbled:
  `pdftoppm -f N -l N -r 300 -png '<pdf>' '<scratchpad>/<id>/pN'` (one page at a time),
  then crop to the clause with Python PIL (about a quarter to a third of the page height
  per image, full width) and Read the crops. Do not quote or cite from the default Read
  `pages` view.
- Use `pdftoppm` into the session scratchpad, never `regintel render-pages` (it wipes its
  own directory under `scratch/`) and never a folder inside the repo.
- Quote proposed text from the 300 dpi crop. If a phrase is still unreadable at 300 dpi,
  do not guess or fill it with "…": tell the user the exact page and line (for example
  "หน้า 9, ย่อหน้าที่ 2 ของข้อ 4.1.3, บรรทัดที่ 2") so they can read it themselves.

Keep a page map: "หน้า N" always means the Nth page of the PDF file, never a printed page
number and never a gazette (เล่ม/ตอน/หน้า) reference. Note the numbering scheme of the
announcement (ข้อ, วรรค, sub-items such as 6.1 (1)) before checking.

## 3. Check the summary
Number the lines of the summary file (e.g. `cat -n`) so every finding has a line number.
Run `.venv/bin/python -m regintel check-summary 'summaries/replacements/$ARGUMENTS.md' --new`
(offline, read-only; do not pass `--fix`) and include its ERROR/WARNING lines in the report.

Then check each point below against the PDF:

a. **Subject and citation.** Every bullet under "ใครได้รับผลกระทบ" and "สิ่งที่ผู้ประกอบการต้องทำ"
   has a citation as its last element AND starts with an explicit subject, using the
   announcement's own wording for who acts. A generic default subject (e.g. "ผู้ประกอบการ" or
   "ผู้รับอนุญาต" when the text says something else, such as "ผู้ประสงค์ยื่นคำขอ", "ผู้ขอรับ…",
   "สำนักงานฯ") is a finding.
b. **Citation accuracy.** Each citation really supports its bullet: right ข้อ, right วรรค,
   right sub-item, and, where "หน้า N" is used, the PDF page number.
c. **Order.** Bullets follow the order of ข้อ/วรรค in the announcement.
d. **Coverage.** List every ข้อ or sub-item in the PDF that imposes an obligation, deadline or
   condition but is not covered in the summary, including skipped sub-items (e.g. 6.1 (1) →
   (3) with (2) missing). Walk the PDF clause by clause, not from the summary.
e. **Exact values.** Every number, date, duration, count, fee and threshold in the summary
   (all sections, including สาระสำคัญ and ข้อมูลเอกสาร) matches the PDF exactly. Convert Thai
   digits and Buddhist-era years only to compare; report any mismatch.
f. **Rule 8 completeness** (see "Completeness" in `.claude/agents/announcement-summariser.md`):
   every material fact appears with its citation: operator duties, deadlines and time limits,
   fees, numeric criteria and thresholds, agency commitments (review times, validity periods),
   scope and exclusions, scope-deciding definitions, legal basis, announcements cancelled or
   amended, effective date. Also check, if the announcement has them: the end date of a
   measure, and revocation / termination / expiry conditions. Internal inconsistencies in the
   announcement are stated as written, not resolved.
g. **No leakage, no inference (Option B).** No internal labels or template text in the content
   (e.g. "(รูปแบบ วันประกาศในราชกิจจานุเบกษา)", placeholders, `[อ่านไม่ออก]` left unresolved
   without reason), and nothing beyond what the announcement states in so many words: no
   audience derived from legal effect, no list turned into a duty, no self-check advice, no
   "therefore" conclusions. Where a section has nothing stated, it must use the fixed sentence
   from the agent prompt.

Do not report style preferences. Report only what the checks above support.

## 4. Report
Give a short verdict line (counts per category a–g), then ONE table of findings:

| # | บรรทัด | ปัญหา (check a–g) | หลักฐานใน PDF (ข้อ + หน้า PDF) | ข้อความที่เสนอ | ถ้อยคำ |
|---|---|---|---|---|---|

- Last column "ถ้อยคำ" is `ตามต้นฉบับ` when the proposed text follows the PDF wording
  closely (only a subject added, a connective, or a citation changed), or `ถอดความ` when it
  paraphrases, condenses, merges clauses or reorders words. Be strict: if in doubt, mark
  `ถอดความ`. For every `ถอดความ` row, name below the table which words differ from the PDF
  and quote the PDF wording, so the user can decide whether to keep the closer original.
  Prefer `ตามต้นฉบับ` wording whenever the clause is short enough to quote.

- One row per finding; line number is the summary file's line (use "—" for a missing item and
  say after which line it would go).
- Evidence: the clause (ข้อ / วรรค / sub-item) and PDF page, with the exact PDF wording or
  value quoted as needed.
- Proposed text: the full replacement line, ready to paste, with its citation. For deletions
  write "ลบบรรทัด". Keep the Thai wording of the announcement.
- Number the rows so the user can answer "apply 1, 3, 5".
- Say plainly what could not be verified (unreadable pages, unclear scans), and if there are
  no findings say so.

## 5. Apply only on confirmation
Stop after the report and wait. Apply only the rows the user confirms.

1. **Snapshot first, before any edit:**
   `cp 'summaries/replacements/$ARGUMENTS.md' '/tmp/$ARGUMENTS.before.md'`
   (outside the repo; overwrite an older snapshot of the same id). Confirm the copy exists. If the copy fails, stop and make no edit.
2. Edit only `summaries/replacements/$ARGUMENTS.md` with the Edit tool (several rows in the
   same region: re-read the file first so line numbers are current).
3. Re-run `.venv/bin/python -m regintel check-summary 'summaries/replacements/$ARGUMENTS.md' --new`
   and report the result.
4. **Show exactly what changed:** run
   `diff -u '/tmp/$ARGUMENTS.before.md' 'summaries/replacements/$ARGUMENTS.md'`
   and show its full output (do not summarise or truncate it). If the diff is empty, say so.
5. **Paraphrase flag:** from the diff, list every added or changed line whose wording does
   not closely follow the PDF (condensed, merged, reworded, reordered), with the PDF wording
   beside it. If there are none, say "ไม่มีถ้อยคำที่ถอดความ".
6. Remind the user that nothing was approved or committed; they run
   `.venv/bin/python -m regintel approve $ARGUMENTS` themselves.
