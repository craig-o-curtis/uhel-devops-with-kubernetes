# Coursework for DevOps with Kubernetes, 2026, University of Helsinki

[![CI](https://github.com/craig-o-curtis/uhel-devops-with-kubernetes/actions/workflows/ci.yml/badge.svg)](https://github.com/craig-o-curtis/uhel-devops-with-kubernetes/actions/workflows/ci.yml)

Course link: <https://courses.mooc.fi/org/uh-cs/courses/devops-with-kubernetes-2026>

## Exercises

### Chapter 2

<!-- Add a line per exercise, for example:
- [1.1.](https://github.com/craig-o-curtis/uhel-devops-with-kubernetes/tree/1.1/log_output)
-->

## After each exercise

Each exercise is done on its own branch (`1_1` for exercise 1.1) and merged into `main` through a PR.

1. Add the exercise's link to the list above.
2. Push the branch, open a PR and merge it.
3. Make the release the course asks for, on `main`:

   ```sh
   gh release create 1.1 --target main --title 1.1 --notes "Exercise 1.1"
   ```

4. Submit `https://github.com/craig-o-curtis/uhel-devops-with-kubernetes/releases/tag/1.1` on the course page.

With an agent, paste the exercise into the chat and say when it is done; the agent guides you and does this flow. How I use AI in this repo, and how it is kept to a learning tool: [AI_ARCHITECTURE.md](AI_ARCHITECTURE.md).
