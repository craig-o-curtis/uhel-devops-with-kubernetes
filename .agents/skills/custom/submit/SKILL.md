---
name: submit
description: Submit one finished exercise — check the course's submission rules, commit, push the branch, open the PR, then after the learner's yes merge it and create the GitHub release named for the exercise. Use when the learner says "submit", "ready to submit", "make the PR" or "release it" for a finished exercise, or the exercise skill reaches its end.
---

# Submit an exercise

Take a finished exercise from its branch to a merged PR and a GitHub release
named for the exercise. The release is what the course grades. The learner asking to
submit is the instruction to commit, push and open the PR. Merging and
releasing wait for one more yes.

`<n>` is the exercise (`1.1`), `<branch>` is `<n>` with `_` for `.` (`1_1`),
and `<app>` is the `app:` in `context/exercises/<n>.md` (or ask).

## 1. Check

Stop on the first failure and say what to fix:

- `git branch --show-current` is `<branch>`.
- `gh repo view --json nameWithOwner -q .nameWithOwner` works. If there is no
  remote, show the `gh repo create` command from the root `README.md` and stop.
- `gh release view <n>` fails (the release must not exist yet). If it exists,
  see "Fixing a release".
- `<app>/README.md` says how to build, start and deploy the app.
- The root `README.md` has a line linking `tree/<n>/<app>` in this repo. If
  missing, add it under the right chapter (exercises `1.x` are chapter 2) and
  say so.
- The `check-manifests` skill reports no problems in `<app>/manifests/`.
- No secrets in the diff: no kubeconfig, key file, `.env`, or a `Secret` with
  real values.
- Last: run the `progressive-disclosure` skill. Every Markdown file must be
  150 lines or fewer. Files it splits go into this commit; say which.

## 2. Commit, push, open the PR

Show `git status --short`. Stage only this exercise's files, `NOTES.md`, and any
`progressive-disclosure` splits (ask if anything else looks unrelated) and commit as `Complete <n>`, with no `Co-Authored-By`. Then:

```sh
git push -u origin <branch>
gh pr create --base main --title "<n>: <short title>" --body "<3-6 plain lines: what it built, how it was checked>"
```

The body ends with an `AI help:` line copied from **AI help used** in
`context/exercises/<n>.md` (for example `AI help: hints only`). Never leave it
out or soften it: it is how the repo stays honest about AI use.

## 3. Merge and release

First wait for CI: `gh pr checks <branch> --watch`. If a check fails, stop,
say which one, and help the learner fix it. Then ask one question: "Merge the PR for `<n>` into main and create release `<n>`?"
On yes:

```sh
gh pr view <branch> --json body -q .body > "$TMPDIR/pr-body.md"
gh pr merge <branch> --squash --subject "Complete <n>" --body-file "$TMPDIR/pr-body.md" --delete-branch
sha=$(gh pr view <branch> --json mergeCommit -q .mergeCommit.oid)
gh release create <n> --target "$sha" --title "<n>" --notes "Exercise <n>: <short title>"
git switch main
git pull --tags
```

Reply in 3 lines: the PR URL, the release URL
(`https://github.com/<owner>/<repo>/releases/tag/<n>`, which the learner submits on
the course page), and the next section or exercise.

## Fixing a release

If an exercise changes after release, merge the fix the same way. Then, after
asking, move the release to the new squash commit:

```sh
gh release delete <n> --cleanup-tag --yes
gh release create <n> --target <merge-commit-sha> --title "<n>" --notes "Exercise <n>"
```

## Rules

- Never force-push, rewrite `main`, or skip a failed check.
- One exercise per PR and per release.
- Write in plain English (`plain-english` skill).
