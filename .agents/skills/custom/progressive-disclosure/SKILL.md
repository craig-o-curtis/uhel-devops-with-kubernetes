---
name: progressive-disclosure
description: Keep every Markdown file at 150 lines or fewer by moving detail into a references/ folder that is read only when needed. Use as the last check before a pull request (the submit skill runs it), or when the learner asks to check file sizes or split a long doc or skill.
---

# Progressive disclosure

A reader (person or agent) should get what they need every time from the main
file, and open the detail only when they need it. A file over **150 lines** has
stopped doing that. Split it.

## 1. Find the files

Check every Markdown file this branch adds or changes, plus the agent files,
which are always checked:

```sh
{ git diff --name-only main...HEAD; git status --porcelain | cut -c4-; } \
  | grep '\.md$' | sort -u
ls AGENTS.md .agents/skills/custom/*/SKILL.md .agents/skills/custom/*/references/*.md 2>/dev/null
```

Skip:

- installed skills (any skill listed in `skills-lock.json`): they are not ours
  to edit
- `context/` and `learning/`: git-ignored working notes
- `NOTES.md`: the learner's course notes have no line limit

## 2. Count

```sh
wc -l <files> | sort -n
```

If every file is 150 lines or fewer, reply "All Markdown files are within 150
lines" and stop.

## 3. Plan the split

For each file over the limit, decide what stays and what moves:

| Stays in the main file                         | Moves to `references/`                         |
| ---------------------------------------------- | ---------------------------------------------- |
| What it is, and when to use it                 | Long examples, templates and file formats      |
| The steps needed every time                    | Rare branches: error handling, fixing mistakes |
| The rules that always apply                    | Big reference tables, option lists             |
| A link to each reference, with when to read it | Background and reasoning                       |

Where references go:

- a skill: `.agents/skills/custom/<skill>/references/<topic>.md`
- any other file: a `references/` folder next to it, such as
  `log_output/references/<topic>.md`

Name each reference by its topic (`fixing-a-release.md`, not `part-2.md`). One
topic per file.

**Who decides:**

- **Agent files** (`AGENTS.md`, custom skills, `AI_ARCHITECTURE.md`): split them
  yourself, then show the result.
- **The learner's files** (app READMEs): show the plan and ask
  first. They wrote them; they decide how they are organised.

## 4. Split

1. Move each piece into its reference file word for word. Rewording is a
   separate change.
2. Where the piece was, leave one line that says when to read it:
   "To move a release after a fix, read
   [`references/fixing-a-release.md`](references/fixing-a-release.md)."
3. Keep references **one level deep**: a reference never links to another
   reference. The main file links to all of them.
4. Never keep the same text in two places.

## 5. Verify

- Every file is now 150 lines or fewer, references included:
  `wc -l <main file> <references>`.
- Every link resolves:
  `grep -o '](references/[^)]*)' <main file>`, then `test -f` each path.
- Nothing was lost: every heading from the original file appears in the main
  file or one of its references.
- `npx prettier --write` on every changed file.
- If a skill's folder layout changed, check `AI_ARCHITECTURE.md` still
  describes it.

## 6. Report

Reply in 5 lines or fewer: which files were split, their new line counts, the
references created, and any split waiting for the learner's yes.

## Rules

- 150 lines is a ceiling, not a target. Do not pad or split a short file.
- A split changes structure only, never meaning.
- Write in plain English (`plain-english` skill).
