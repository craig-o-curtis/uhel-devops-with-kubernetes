# How I use AI in this repository

I use an AI assistant (Claude, through Claude Code) as a **tutor**, not as a
solver. It teaches me the course material, checks that I understand it, and
guides me through the exercises with questions and hints. I write the exercise
code and Kubernetes manifests myself, and I run the commands myself.

This follows the course's own guidance on language models: they are useful for
explaining configurations, clarifying concepts and finding problems in error
messages, but "the responsibility always stays with the programmer", and
without the fundamentals "debugging hard Kubernetes-related issues is just
impossible". The setup below exists so that I learn the fundamentals.

## What the AI does and does not do

| The AI does                                                                 | The AI does not                                          |
| --------------------------------------------------------------------------- | -------------------------------------------------------- |
| Explains the course text I paste, one concept at a time                     | Write exercise code or manifests unless I explicitly ask |
| Checks my understanding with questions after each concept                   | Edit my code or manifests without being asked            |
| Quizzes me, and asks review questions days later                            | Run commands that change my cluster or images            |
| Gives hints when I am stuck: a question, then a doc link, then a field name | Search for or copy other students' solutions             |
| Reviews my manifests and points at problems as questions                    | Hide when it gave me more than a hint (see "Disclosure") |
| Proofreads the notes I write in `NOTES.md`, keeping my voice                | Write my notes for me                                    |

## Architecture

```mermaid
flowchart LR
    C[Course page] -->|I paste a section| L[lesson skill]
    L -->|starts the exercise branch| E[exercise skill]
    C -->|I paste the exercise| E
    L -->|teach, check, quiz| R[(learning record)]
    L -->|I write, the AI proofreads| N[NOTES.md]
    E -->|hints and questions while I write the code| M[my code and manifests]
    M --> K[check-manifests skill]
    K -->|problems reported as questions| E
    E -->|exercise done| S[submit skill]
    S -->|PR with AI-help line, merge, release| G[GitHub release per exercise]
    R -->|review questions at the next session| L
```

| Part                     | File                                            | Role                                                                                                                                                                                                                    |
| ------------------------ | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Instructions             | [`AGENTS.md`](AGENTS.md)                        | The rules every session follows: mentor rules, course rules, $0 cloud limit, git rules                                                                                                                                  |
| `lesson`                 | `.agents/skills/custom/lesson/`                 | Starts the branch for the next exercise, teaches pasted course text by asking questions (method adapted from Jane Street's MIT-licensed `socratic-tutor`), quizzes, tracks a 0–5 level per concept, proofreads my notes |
| `exercise`               | `.agents/skills/custom/exercise/`               | Guides one exercise with questions and hints; I write and run everything                                                                                                                                                |
| `check-manifests`        | `.agents/skills/custom/check-manifests/`        | Validates my manifests (schema, dry run, wiring) and reports; never edits them                                                                                                                                          |
| `submit`                 | `.agents/skills/custom/submit/`                 | Checks the course's submission rules, opens the PR, and creates the release after my yes                                                                                                                                |
| `progressive-disclosure` | `.agents/skills/custom/progressive-disclosure/` | Keeps every Markdown file except `NOTES.md` at 150 lines or fewer, moving detail into `references/`; runs before each PR                                                                                                |
| `plain-english`          | `.agents/skills/custom/plain-english/`          | Writing style for docs, commits and replies                                                                                                                                                                             |
| Installed skills         | [`skills-lock.json`](skills-lock.json)          | Third-party skills, pinned by commit. `wait-what` re-explains something that did not land                                                                                                                               |

`CLAUDE.md` only points Claude Code at `AGENTS.md`.

## How help is limited

When I am stuck on an exercise, the AI helps one step at a time and only moves
to the next step when the previous one did not unblock me:

1. a question that points at the gap
2. the concept, and the kubernetes.io page to read
3. the name of the field or command
4. **only if I explicitly ask:** a starting point, a skeleton with blanks
5. **only if I explicitly ask:** the full answer, with every line explained and
   a question to check I understood it

## Disclosure

If an exercise used step 4 or 5, its exercise notes record which step, and
the pull request for that exercise ends with an `AI help:` line saying so. An
exercise solved with hints only says `AI help: hints only`. So the history of
each release shows how much help it had.

## What was written with AI

- **Exercise solutions** (the app code and manifests in each app folder): written
  by me, with the help described above, disclosed per exercise.
- **Course notes** (`NOTES.md`): written by me. The AI proofreads them and
  edits spelling, wording and formatting, keeping my voice. If a fact is
  wrong it corrects it and tells me what was wrong. It does not add content.
- **Repository setup**: the folder layout, `README.md` structure, editor
  settings, `AGENTS.md`, the custom skills, the CI workflow
  (`.github/workflows/ci.yml`) and this document were written with the AI's
  help.

## What stays private

`context/` (my notes on the exercise in progress) and `learning/` (my record of
what I have learned and when to review it) are git-ignored. They are personal
study notes, not submissions. Everything submitted for the course is in the
app folders and their releases.

## Course rules this follows

- Every exercise is my own work, submitted as a GitHub release named for the
  exercise, with a link in [`README.md`](README.md).
- No code is copied from other students. The course's example repository
  ([mluukkai/KubernetesSubmissions](https://github.com/mluukkai/KubernetesSubmissions))
  was used only for the folder layout it recommends.
- The course runs at no cost to me: no paid cloud resources are used.
