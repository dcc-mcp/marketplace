---
name: dcc-mcp-contributor
description: Guide a first-time contributor or their agent through a public DCC-MCP pull request — Conventional Commit titles, the local preflight, the PR template, and where the release boundary is. Use when asked to contribute to a DCC-MCP repository, add a marketplace entry, or prepare a draft PR.
---

# DCC-MCP contributor

Use this Skill when a contributor or their agent prepares a change for a public
DCC-MCP repository. It is an aid for the contribution flow only. It does not
join a Skill bundle, install software, or grant any permission, and it does not
replace the documents it points to.

## Read the rules in this order

1. **Shared rules (single copy):**
   [`public-contribution-contract.md`](../public-contribution-contract.md).
   Commit and pull request titles, the fork-to-draft sequence, the public text
   boundary, and the release boundary all live here. Do not restate them.
2. **This repository's rules:** its agent instructions and `CONTRIBUTING.md`.
   They add the one local preflight command and the local layout rules.
3. **Repository differences:**
   [`repository-differences.md`](../repository-differences.md) when working in
   a repository other than this one.

If a local document contradicts the shared contract, follow the local document
for repository-specific facts (commands, layout, release trigger) and note the
conflict in the review — do not silently rewrite the shared rules.

## The flow

1. Confirm the work is a fork-and-branch change, not a direct commit to the
   default branch.
2. Read the repository's agent instructions and `CONTRIBUTING.md` before
   editing.
3. Make one focused change. In this repository that means a catalog metadata
   change; implementations live in the source repositories named by each
   entry.
4. Run **the repository's own** preflight through
   [vx](https://github.com/vx-org/vx). In this repository (which has no
   justfile) that means `vx uv run --python 3.12 --with jsonschema python
   scripts/validate_marketplace.py all`; in a repository with a justfile use
   `vx just <recipe>`. Do not import a check from another repository. See
   `repository-differences.md` for the exact command per repository.
5. Write a Conventional Commit title and use the repository's configured author
   identity. Do not change a global Git identity for the task.
6. Fill in the pull request template with what changed, why, how it was checked,
   and any limitation. Keep private identifiers and local paths out of public
   text.
7. Open a **draft** pull request. Stop there. Do not merge, tag, publish, bump a
   version, or change permissions.

A contributor who does not use this Skill can complete the same flow by reading
the two documents in step 1. Nothing in this Skill is mandatory to contribute.

## Worked example

[`examples/first-contribution.md`](examples/first-contribution.md) walks through
two drafts that were run from clean checkouts: a third-party catalog entry in
this repository and a documentation-link fix in Core. Each records the title,
the real preflight command and result, the pull request body, and the exact
point where the contributor stops.

## Boundaries

- This Skill never runs a release, signs an artifact, or edits a workflow.
- It never installs software or executes third-party skill content from a
  catalog entry.
- It never contacts a contributor or posts outside the current review flow.
