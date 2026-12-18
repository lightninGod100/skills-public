---
name: asd-ste100
description: Answer a question or task in ASD-STE100 Simplified Technical English, using a local copy of danyuchn/asd-ste100-skill (v0.4.0). Use when the user triggers it by name (/asd-ste100), optionally with strict, flavored, table, lint or rewrite, followed by the question or task.
argument-hint: "[strict|flavored] [table] [lint] [rewrite] <question or task>"
---

# /asd-ste100 — answer in STE

Answer the user's question or task. Write the final answer in ASD-STE100 Simplified
Technical English, using the skill `asd-ste100` (v0.4.0) from a local copy.

Skill home (all relative paths in SKILL.md resolve against this folder):
`~/.claude/vendor/asd-ste100/`

## Default behavior: ANSWER, do not rewrite

The input is a question or a task. It is NOT text to rewrite.
Do the work to find the real answer. Then write that answer in STE.
Never reply with a rewritten version of the question.

## Steps

1. Read `~/.claude/vendor/asd-ste100/SKILL.md` in full. Its writing rules
   apply to your answer. Ignore its "rewrite the user's text" framing.
2. Parse the arguments the user gave after the skill name.
   - Leading option words, in any order, before the question:
     - `strict` or `flavored` — force that mode. Without one, use `flavored` for explanations
       and `strict` for procedures or error text.
     - `table` — after the answer, add the SKILL.md rule table, with exactly the columns
       `Rule violated | Original | Simplified`. Original is your first draft, Simplified the
       final text.
     - `lint` — also show the raw linter output for the final answer.
     - `rewrite` — old behavior: treat the rest as text to rewrite, as SKILL.md describes.
       If the rest is a path to an existing file, read it. Never edit that file.
   - The rest is the question. If it is empty, ask the user for it and do nothing else.
3. Work out the answer, following the project instructions in the working folder:
   - Verify facts in the code, docs or environment now. Do not answer from memory.
   - Pick the right repo first. Ask if the repo is not clear.
   - Read-only. Never edit files or write to a database to answer.
   - Do not narrate the search. Report only the result. Write no text before the final
     answer, also not between tool calls ("Now I check...").
4. Write the answer as short as the question allows. Say what was asked, nothing more.
   - Keep every fact, condition and hedge. A guess stays a guess. Add no claim you did not verify.
   - Do not open with a bare "Yes." or "No." when the source is a guess, a "may", or not
     confirmed. Say what the code shows, then the open point. When the source says "not
     confirmed", keep those words.
   - Put file paths, commands and code names in backticks, so the linter skips them.
   - Keep a path with a line number when it proves the answer.
5. Check the final answer with the linter:
   `python3 ~/.claude/vendor/asd-ste100/scripts/ste-lint.py`
   Pipe the answer on stdin with a quoted heredoc (`<<'STE_EOF'`). Do not write temp files.
   Fix hard violations and run once more. If a violation stays because fixing it would
   lose precision, keep it and add one `Kept as-is:` line.
6. Output only the final answer. No preamble, no mode announcement, no violation count.
   Add the `table` and `lint` output only when the user passed those options.

## Limits

- Do not edit or move anything in the skill home folder.
