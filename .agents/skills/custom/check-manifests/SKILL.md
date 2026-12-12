---
name: check-manifests
description: Check the Kubernetes manifests the learner wrote and report problems as a mentor would — where each problem is and what to look at, never the fixed YAML, never an edit. Use when the learner asks to check, validate or lint their manifests, or when the exercise or submit skill reviews their work.
---

# Check manifests

Find what is wrong in the learner's manifests and tell them where to look. **Report
only:** never edit a file, never paste a corrected manifest, unless they ask for
the fix in plain words.

Target: the folder or file the learner names, else every `manifests/` folder.

## 1. Collect the files

The target, or else every `*.yaml` and `*.yml` under any `manifests/` folder:

```sh
find . -path ./.git -prune -o -path '*/manifests/*' \( -name '*.yaml' -o -name '*.yml' \) -print
```

## 2. Schema check (always)

kubeconform checks each resource against the Kubernetes schema: wrong types,
misspelled or unknown fields, missing required fields. It runs in Docker, so
nothing needs installing:

```sh
docker run --rm -v "$PWD:/work:ro" -w /work --entrypoint /kubeconform \
  ghcr.io/yannh/kubeconform:v0.8.0 -strict -summary -ignore-missing-schemas <files>
```

`-ignore-missing-schemas` skips custom resources (for example Traefik's), so
say which resources were skipped.

## 3. Cluster dry run (when a cluster is up)

Run `kubectl config current-context` and say which cluster it is. If it answers,
run a server-side dry run. The API server checks what the schema cannot, such as
invalid enum values and admission rules, and changes nothing:

```sh
kubectl apply --dry-run=server -f <file>
```

If no cluster answers, say this stage was skipped.

## 4. Wiring check (read the files)

Schemas check one resource at a time. The common beginner bugs are between
resources, so check these by reading:

- A Deployment's `spec.selector.matchLabels` matches its Pod template labels.
- A Service's `selector` matches the Pod labels it should reach.
- A Service's `targetPort` matches a `containerPort` (or the port the app
  listens on, from its code or README).
- An Ingress backend names a Service and port that exist.
- A `volumeMounts` name matches a `volumes` entry, and a
  PersistentVolumeClaim it uses exists.
- Every name a resource refers to (ConfigMap, Secret, Service) exists in these
  files or is created by a documented command.
- `image` has a tag, not just `latest` (see AGENTS.md "Image tags").

## 5. Report

Group by file. For each problem, one bullet:

- `path:line` — what is wrong, in one plain sentence — a question that points at
  the fix ("Which label do the Pods carry?") — the kubernetes.io page.

Then one summary line: resources checked, problems found, stages skipped.
If everything passes, say so in one line and name which stages ran.

## Rules

- Read-only. The only commands are `find`, the kubeconform container,
  `kubectl config current-context` and `kubectl apply --dry-run=server`.
- Never weaken the check (no dropping `-strict`) to make a file pass.
- Write in plain English (`plain-english` skill).
