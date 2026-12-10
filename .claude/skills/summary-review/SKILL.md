---
name: summary-review
description: "The completeness rubric for reviewing a regintel summary of a Thai FDA announcement against its PDF (what counts as an omission and as an error). Use when judging whether a summary states everything a clause states."
---

# Reviewing a summary against its PDF

## The omission rule
- Every duty, condition and exception a clause states must be named in some bullet, briefly, with its ข้อ cited.
  Details may be left to the PDF. A vague pointer that names nothing ("ตามความเหมาะสม", "หรือเข้ากรณีที่แนวทางระบุ")
  counts as an omission.
- Enumerated lists may be condensed, but distinct types the clause separates must each be named, not merged.
- In coverage lists, an item maps to a bullet only if that bullet names it.
- A clause runs until the next ข้อ heading, across page boundaries.
- Finding kinds: `merged_items` only when two or more distinct types the clause separates were merged into one
  named item. A bullet that points at conditions or items without naming them is `vague_pointer` (for example
  "ตามความเหมาะสม", "ข้อใดข้อหนึ่ง (1)-(5)", "ตามที่กำหนด").

## How to apply it
1. For each ข้อ the summary cites, and for the other ข้อ in the same section of the PDF, follow the clause
   from its heading to the next ข้อ heading (over page breaks) and list its duties, conditions,
   exceptions and enumerations.
2. Map every item to the summary line whose bullet names it (with the ข้อ cited). An item with no such line,
   or only a vague pointer, is an omission, reported on
   the bullet that cites the clause (or on the section heading when no bullet cites it).
3. A condensed list is fine if each distinct type the clause separates is named; types merged into one are an
   error (`merged_items`).
4. A modal changed (must/may/should), a dropped condition, a wrong actor, a wrong value or citation are
   errors. Recommendations ("แนะนำ", "ควร") belong in สาระสำคัญ, not in สิ่งที่ผู้ประกอบการต้องทำ.
5. OCR is a lead; an opened 300 dpi crop of the item's own page and strip is proof. Digits are read from
   the image (a strip and a zoom of the same page), never from OCR.

6. **Gap-fill, then advisory.** The gate turns coverage gaps (a cited clause with no accepted item, or list markers in a
   clause's OCR text that no item quotes: the enumeration check) into a gap-fill request; the verifier runs
   once more on only those clauses, its items are merged, and the gate re-runs. One gap-fill round per
   review. What remains after it is **advisory**, not an escalation: enumeration shortfalls and the omissions the
   gate derives from the coverage list are listed in the review report (`advisory`) and put an auto-approved
   summary in the spotcheck queue (`regintel spotcheck` lists every such summary, beyond the first ten). Still
   escalating: a finding quote not on its page, fixer scope violations, unverifiable numbers or dates, verifier
   findings still open after the fixer, a missing coverage list, a rejected "none" item, and `missing_clauses`
   (clauses the summary itself cites that no accepted item covers).

The enforcing code is in `regintel/review_gate.py` (`check_coverage`, `decide`); the verifier prompt is
`.claude/agents/summary-verifier.md`.
