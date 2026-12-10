# regintel-agent-exam

Take-home exam, course 1501406-66 (Applications of AI in Pharmaceutical Sciences): the AI agent of the Phylax RegIntel module.

The agent turns a hand-downloaded Thai FDA announcement PDF into a reviewed Thai summary. Three Claude agents (summariser, verifier, fixer) do the judgement work. Code gates decide pass or escalate.

## Files

| Path | What it is |
|---|---|
| `AGENTS.md` | Exam item 4: agent instructions with the 7 required headings (86 lines) |
| `CLAUDE.md` | The project rules Claude Code reads in the real `regintel` repo |
| `.claude/agents/` | The agents: `announcement-summariser`, `summary-verifier`, `summary-fixer`, `build-critic` |
| `.claude/skills/summary-review/SKILL.md` | Skill: the completeness rubric for reviewing a summary |
| `.claude/commands/` | Skills as slash commands: `/summarise-inbox`, `/auto-review`, `/review-replacement` |
| `Take home AI Agent regintel ข้อ 1-6.docx` | Written answers to items 1 to 6, with both diagrams |

## Not included

The Python code (`regintel/`), the database and the PDFs stay in the private `regintel` repository. The tools in item 6 are subcommands of `python -m regintel`, described in the Word file.
