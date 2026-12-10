# Public contribution contract

This is the single copy of the contribution rules shared across the public
DCC-MCP repositories. Other repositories link to this file and keep only their
own differences; they must not restate these rules in their own words. Agent
instructions, `CONTRIBUTING.md` files, and Skills point here instead of copying
sections.

Scope: what a contributor or a contributor's agent does before a pull request
is ready for review. Repository-specific commands live in each repository's own
build instructions. This contract does not cover merging, tagging, releasing, or
changing permissions.

## Commit and pull request titles

Use [Conventional Commits](https://www.conventionalcommits.org/) for both the
commit and the pull request title. Keep the two consistent: depending on the
repository's merge policy, either may be the text that lands on the default
branch.

```text
<type>(<optional scope>): <imperative summary>

optional body
optional BREAKING CHANGE footer
```

Recognized types:

| Type | Use for |
|------|---------|
| `feat` | A new user-visible capability or catalog entry |
| `fix` | A correction to existing behavior or metadata |
| `docs` | Documentation or metadata copy only |
| `ci` | Build, workflow, or validator configuration |

Other Conventional Commit types (`build`, `chore`, `refactor`, `test`, `perf`)
are valid when they describe the change; the four above are the ones most
contributions use. A scope is a short noun such as `catalog`, `validator`, or
`docs`; use it when it helps a reader filter history, and omit it otherwise.

Write the summary in the imperative present tense ("add", not "added" or
"adds"), keep it lowercase, and do not end it with a period. Keep it short
enough to read in a changelog line. Breaking changes are allowed: put
`BREAKING CHANGE: <what changed and how to migrate>` in a footer, or append `!`
to the type/scope (`feat(catalog)!: ...`). Either form tells tooling and readers
that a migration is required.

Pick one type for the whole change. A pull request that changes both behavior
and documentation is described by its primary effect; do not split one logical
change only to manufacture a second commit.

## From fork to ready draft

Every public repository follows this order. Only the command in step 4 is
repository-specific.

1. **Fork and branch.** Fork the repository in your own account and create a
   topic branch. Do not commit to the default branch of the upstream repository.
2. **Read the local contract.** Open the repository's agent instructions and
   `CONTRIBUTING.md` before editing. They link back to this contract and add the
   repository's own rules.
3. **Make the change.** Keep it focused. Follow the existing layout: this is
   usually a small, reviewable diff, not a rewrite of surrounding code or
   metadata.
4. **Run the repository's preflight.** Use the exact check documented by that
   repository. A pull request is not ready until the local preflight passes.
   Running a check is not the same as publishing or releasing.
5. **Write the commit title.** Apply the title rules above. Use the repository's
   configured author identity; do not change a global Git identity for one task.
6. **Fill in the pull request template.** Use the repository's template when it
   has one. Describe what changed and why, how it was verified, and any
   remaining limitation. Keep internal coordination, private identifiers, and
   routing notes out of public text.
7. **Open a draft pull request.** A draft is sufficient for review. A
   contributor or their agent does not merge, label for release, tag, publish,
   or change repository permissions.

### Local toolchain

Run local checks through [vx](https://github.com/vx-org/vx) so contributor and
agent environments use the same versions the project pins. Where a repository
has a justfile, use `vx just <recipe>`; where it does not, use `vx uv run` or
`vx python` directly. The command is still the repository's own preflight from
step 4 — vx is only the runner, not a new set of checks. Concrete per-repository
commands are listed in
[the repository differences](repository-differences.md).

## Public text boundary

Anything that reaches a public surface — commit messages, pull request titles
and bodies, comments, and documentation — must be safe to publish. Keep the
following out of it:

- local filesystem paths, machine names, and local user names;
- internal issue identifiers, workspace or agent identifiers, and private
  hostnames;
- tokens, secrets, credentials, and private configuration values;
- internal review or dispatch metadata and agent-to-agent handoff notes.

Write technical prose in English. Quoted commands, errors, and identifiers stay
verbatim. When a failure must be reported publicly, describe its effect and
keep logs that contain private details in the internal record instead.

## Pull request CI is not a release

Passing pull request checks means the change is ready for human review. It does
not publish anything, move a version, or create a release. Version numbers,
tags, changelogs, and release artifacts are managed by each repository's
maintainers through that repository's own automation; contributors and their
agents do not bump versions, create tags, or trigger a release.

Write the title as the durable entry it may become: if the repository merges by
squash and uses the pull request title, that title is what lands on the default
branch. Merge behavior is repository-specific — some repositories take a single
commit title instead of the pull request title — so confirm the merge policy in
the repository before assuming which text survives. Either way, keep the commit
title and the pull request title consistent so both read correctly as a
changelog line. Per-repository release triggers, signing, and acceptance gates
are documented in each repository and are outside this contract.

## Third-party catalog entries

A third-party directory entry is metadata about someone else's package. It is
not a license to publish that package and not an endorsement. When contributing
an entry:

- **License and maintainer.** Name the real maintainer and record the package
  license. Do not claim ownership of third-party work.
- **Immutable pin.** Point an official entry at a full commit SHA that resolves
  in the source repository. A branch or tag tip that moves later is not an
  immutable identity.
- **Minimal Core.** Declare the lowest Core version actually tested, not an
  arbitrary recent one.
- **Install on demand.** Declare every installable directory explicitly and
  keep installation optional by default; marketplace entries never install
  automatically.
- **Test scope.** Verify only what the entry claims: schema and metadata,
  prompt fields, and where the repository supports it, that the pin resolves
  and the declared roots exist. Do not fetch or execute third-party content.
- **Catalog version.** Three versions move independently: the *catalog
  version* (the registry's own release), the *plugin/skill version* (the
  third-party package's Semantic Version), and `minCoreVersion` (the lowest
  Core release actually tested). Follow the repository's catalog versioning
  rule: for the official catalog, correcting metadata or a pin is a patch
  change, adding or removing an installable entry is a minor change, and a
  breaking schema change is major and coordinated with Core. A **pin-only
  refresh** illustrates the split: when the maintainer only replaces an
  immutable `source.ref` with a newer commit and nothing else changes, bump the
  catalog patch version, leave the plugin's Semantic Version untouched, and
  keep `minCoreVersion` at the lowest Core release that was actually verified
  against the new pin. Do not raise `minCoreVersion` just because the pin is
  newer.
- **Attestation.** Catalog attestations are produced by the repository's own
  publishing workflow. A contributor prepares metadata; they do not generate,
  edit, or sign attestations.

## Official releases

Official releases are performed only by repository maintainers. Existing
signing and publishing mechanisms — product attestations, identity-based
publishing credentials, and acceptance gates — stay under maintainer control.
Contributors and agents stop at a ready pull request. They do not publish
packages, change workflow permissions, or bypass a merge gate.

## Using an agent

A contributor who works with an agent can ask it to follow this contract and a
repository-local Skill that points to it. The Skill is an aid, not a gate: a
contributor who does not use a Skill must be able to complete every step above
by reading the linked documents. See
[dcc-mcp-contributor](dcc-mcp-contributor/SKILL.md) for the agent-facing entry
point and [the repository differences](repository-differences.md) for where
each repository diverges from this contract.
