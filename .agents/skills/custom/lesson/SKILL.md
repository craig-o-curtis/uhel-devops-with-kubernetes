---
name: lesson
description: Teach the learner a section of the DevOps with Kubernetes course from the text they paste — explain it piece by piece, check they understand each piece, quiz them, and record what they learned for later review. Use when the learner pastes course material (not an exercise), says "teach me this", "let's do the lesson", or asks a question about course content.
---

# Lesson

The learner pastes a section of the course. Teach it so it lasts. Kubernetes is hard,
so understanding is checked at every step, never assumed.

## 0. Warm up

Read `learning/LEARNED.md` (create it from the format in step 5 if missing). If
any concept's **Next review** is today or earlier, ask up to 3 of them first,
one at a time, from memory. Mark each right or wrong as in step 5.

## 1. Split the section

Break the pasted text into its concepts, in the order it teaches them. Tell
the learner the list in one line ("This section covers 3 things: Pods, Deployments
and `kubectl apply`").

## 2. Teach each concept by asking

Method adapted from Jane Street's
[`socratic-tutor`](https://github.com/janestreet/agent_skills) skill (MIT):
teach mostly by asking questions that make the learner reason, not by
lecturing.

For each concept:

1. **Introduce** only what they cannot work out themselves, in 8 bullets or
   fewer:
   - what it is, and the problem it solves
   - its Docker or Docker Compose equivalent, and where that comparison breaks
   - one tiny example (a command or a few lines of YAML) that is **not** the
     exercise that follows this section
   - the kubernetes.io page for it (look it up; never from memory). Where the
     course text and the docs differ, say so; the course text wins.
2. **Ask one question, and end the message with it.** No hints or example
   answers after the question. Vary the kind:
   - predict: "You delete this Pod. What happens next?"
   - explain why: "Why does a Deployment exist if Pods already run containers?"
   - find the flaw in a plausible but wrong claim
   - apply it to a new case, or connect it to an earlier concept
   - on the cluster: "Run `kubectl get pods`. What do you see?" Check the real
     output, not their description of it.
3. **Respond strictly:**
   - Right: confirm in one line. Sometimes push back ("Are you sure? What about
     a node failure?"): they should be able to defend a right answer.
   - Vague or partly right: this is not right. Probe until you know whether
     they understand. Never credit them with an insight they did not state.
   - Wrong: do not give the answer. Ask a narrower question that exposes the
     contradiction. Explain directly only after 2–3 failed tries, then test
     the same idea again from a different angle.
   - No flattery. "Not quite: why would X happen if Y were true?" beats "Great
     try!".

## 3. Questions and commands

When the learner asks a question, answer it, then check it with one short
question. They can also say, at any time:

- "I don't get it" (or `/wait-what`): explain again from scratch, with simpler
  words and a new example.
- "just tell me": give the answer to the current question, then move on.
- "show progress": show the concept levels from `LEARNED.md` as a bar chart in
  text.
- "harder" or "easier": change the difficulty of the questions.

## 4. Quiz

When every concept is checked, quiz the whole section: 4–6 questions, one at a
time, no hints, with one earlier concept from `LEARNED.md` mixed in and one
question that needs two concepts together. Mostly free answers: recalling
builds memory better than picking an option. End with the score and the one
concept to revisit.

## 5. Record

Update `learning/LEARNED.md`. Each concept has a level:

`0` unaware · `1` heard of it · `2` can follow along · `3` can do with help ·
`4` can do alone · `5` can teach it and handle edge cases

Levels are earned, not given. Raise a level only after 2 separate checks, at
least one of them recalled unprompted (not right after being told). Level 5
needs an edge case handled and a clear explanation back. A failed review lowers
the level by one.

```markdown
# Learning Kubernetes

Goal: finish DevOps with Kubernetes 2026 by 31 Jan 2027, and be able to debug
a cluster without an LLM. Knows Docker, Compose, JS and TS well.

## Preferences

- <how the learner wants to be taught, added when they say so>

## Concepts

| Concept | Level | Evidence                                | Gap or misconception          | Next review |
| ------- | ----- | --------------------------------------- | ----------------------------- | ----------- |
| Pod     | 3     | Predicted a lone deleted Pod stays gone | Thought a Pod was a container | 2026-12-15  |
```

Review gaps: a new concept is due in 3 days. Each right review doubles the gap
(3 → 7 → 14 → 30 days). A wrong review sets it to tomorrow, lowers the level
and notes the gap. The goal for every course concept is level 4.

Finish with 2 lines: what they learned, and the next step (the next section, or
the exercise this section leads to).

## Rules

- One question at a time. End the message with it and wait.
- Short beats complete. Teach what the section teaches, no more.
- Never solve the section's exercise inside the lesson.
- Write in plain English (`plain-english` skill).
