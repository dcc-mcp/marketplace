# Repository differences

The [public contribution contract](public-contribution-contract.md) is written
once. Each repository keeps only its own differences and links to that file.
Do not copy the shared rules into another repository: when a rule changes, the
single copy changes and every link follows it.

This page is the rollout index. A repository is "linked" once its agent
instructions, `CONTRIBUTING.md`, and any contributor Skill point here rather
than restating the shared rules. The commands and release triggers below are
the ones each repository actually documents today; verify them again before a
rollout batch, since build and release configuration changes over time.

## Actual preflight and release triggers

Every preflight below is run through [vx](https://github.com/vx-org/vx): a
justfile repository uses `vx just <recipe>`, and this data-only repository uses
`vx uv run --python 3.12 --with jsonschema python ...` directly. vx is the
common runner; the check itself still comes from each repository's own
instructions. Confirm the exact command before a rollout batch.

| Repository | Documented local preflight (via vx) | Version and release owner | Release trigger |
|------------|------------------------------------|---------------------------|-----------------|
| `dcc-mcp/marketplace` | `vx uv run --python 3.12 --with jsonschema python scripts/validate_marketplace.py all` (no justfile) | Maintainers; no version automation; Sigstore attestation after merge | Merge to `main` with a changed catalog; weekly source-refresh draft PR never auto-merges |
| `dcc-mcp/dcc-mcp-core` | `vx just dev` → `vx just test` → `vx just preflight`; docs-only: `vx python scripts/docs_lint.py .` | Release Please owns versions, CHANGELOG, tags, PyPI and GitHub Release | No-input `workflow_dispatch` in a timed window (no schedule fallback) |
| `dcc-mcp/dcc-mcp-cli` | No single preflight; `vx just test` is the full local suite | Maintainers; manual tags; WinGet and Homebrew updated after each release | `push` of a `v*` tag, or `workflow_dispatch` |
| `dcc-mcp/dcc-mcp-desktop` | `vx just validate` (lighter: `vx just test` / `lint` / `check-versions`) | Maintainers; manual tags; Tauri-signed updater assets | `push` of a `v*` tag, or `workflow_dispatch` |
| `dcc-mcp/dcc-mcp-3dsmax` (representative adapter) | `vx just setup` → `vx just check` → `vx just prek`; full: `vx just ci` | Release Please; rewrites version markers, `pyproject.toml`, and `__version__.py` | Daily timed window (06:19 UTC) plus dispatch |

`dcc-mcp-3dsmax` is the representative adapter: it is a real, active repository
with a Python release layout, so it exercises the adapter pattern without
requiring a commercial host. Its release rules pre-1.0 differ from Core: a
breaking change maps to a minor bump and `feat:` to a patch bump, and empty
changelog batches skip release entirely.

## Merge-title behavior

One rule must not be overstated: there is no merge policy configuration in any
of these checkouts. GitHub's choice between the
pull request title and a single commit title on a squash is a repository
setting, not a checked-in file. Write both titles consistently and confirm the
merge behavior in the target repository rather than claiming that a squash
always uses the pull request title.

## What each repository must keep local

- **Preflight command.** The single documented check a contributor runs before
  opening a pull request, expressed with vx. Never copy a command from one
  repository into another.
- **Release trigger.** Who manages versions, tags, changelogs, and publishing,
  and which workflow performs it. Marketplace has no release automation, Core
  and the representative adapter use Release Please with different schedules,
  and CLI/Desktop are tag-driven.
- **Compatibility gates.** Language versions and platform checks that apply to
  that repository only.
- **Entry or code layout rules.** Where files go and which schema or test suite
  governs them.

## What must never be duplicated

- The commit and pull request title format, including `feat`/`fix`/`docs`/`ci`,
  scope, and `BREAKING CHANGE`.
- The fork-to-draft sequence and the public text boundary.
- The statement that pull request CI is not a release and that contributors do
  not change versions, tags, or permissions.
- The third-party entry and official release boundary.

## Rollout, in small batches

1. Keep this repository as the first working example, with one catalog entry
   sample and one documentation/fix sample.
2. For each other repository, open a small pull request that links to the
   contract, keeps that repository's real preflight and release notes, and
   removes any duplicated shared rules. Verify the affected check locally.
3. Use `dcc-mcp-3dsmax` as the cross-repository check before repeating the
   pattern across other adapters.
4. Do not change any repository's release configuration, workflow permissions,
   or automation as part of the rollout. Those stay with their maintainers.

Each batch lands independently and can be reviewed on its own. A repository is
not required to change its release process to adopt the shared contribution
contract.
