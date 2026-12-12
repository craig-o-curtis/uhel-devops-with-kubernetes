---
name: plain-english
description: Write so the reader gets it the first time, following ISO 24495-1:2023. Use whenever composing prose a person will read rather than run — README files, app READMEs, AGENTS.md, plans in context/, comments in manifests and code, commit messages, PR titles and descriptions, handoff notes, and any explanation written back to the owner.
argument-hint: "no arguments needed"
---

# Plain English

Authority: ISO 24495-1:2023, _Plain language — Part 1: Governing principles and
guidelines_ (<https://www.iso.org/standard/78907.html>).

Writing is plain when its intended reader can **find** what they need, gets
**what they need** and little they do not, **understands** it on first reading,
and can **use** it to act. Those four are the standard's governing principles.
The rest of this file is how this repo applies them.

## Who reads it here

- **The owner:** a senior JavaScript and TypeScript engineer who has finished
  DevOps with Docker and is new to Kubernetes. Compare a new idea to its Docker
  or Docker Compose equivalent when one exists.
- **The course reviewer:** reads the root `README.md` and each app's
  `README.md` to find an exercise and start its app. Give them the commands,
  in order, and nothing else.

## Where it applies

- `README.md` files, `AGENTS.md`, `NOTES.md` when asked, and `context/` files.
- Comments in manifests, Dockerfiles and code that explain what or why.
- Commit messages, PR titles and descriptions, and release notes.
- Handoff notes, and anything written back to the owner in a session.

It does not apply to code, YAML keys, identifiers or resource names. Those
follow Kubernetes and JavaScript conventions.

## How

- **Lead with the outcome.** The first sentence says what changed, what
  something is, or what is being asked for. Background follows it and never
  opens.
- **One idea per sentence.** If a sentence needs a second comma to stay
  upright, split it.
- **Active voice with a named actor.** `The Deployment replaces the Pod`, not
  `the Pod is replaced`.
- **Familiar words.** `use` over `utilise`, `so` over `accordingly`, `before`
  over `prior to`. Kubernetes terms stay — Pod, Deployment, Service, Ingress,
  PersistentVolumeClaim — and you define one on first use when the reader
  plausibly lacks it.
- **Concrete over abstract.** Name the resource, the file, the port, the
  image tag. `2/2 Pods Running` beats `the app is up`.
- **Bad news gets a direct sentence.** A bug, a warning, a thing not done, a
  thing not verified. State it; do not soften it into a clause.
- **Structure anything long.** Past a few paragraphs, use headings, tables or
  short paragraphs carrying one point each.

## Plain is not simple

Technical depth stays. This governs how something is said, not how much is
said: a cheat sheet can be long and dense and still be plain, provided each
sentence is short, active and concrete. Never drop detail, numbers or precise
terms to sound simpler. A reader who cannot act on the text has not been
served, however easy it was to read.
