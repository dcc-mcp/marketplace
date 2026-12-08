# Repository differences

The [public contribution contract](public-contribution-contract.md) is written
once. Each repository keeps only its own differences and links to that file.
Do not copy the shared rules into another repository: when a rule changes, the
single copy changes and every link follows it.

This page is the rollout index. A repository is "linked" once its agent
instructions, `CONTRIBUTING.md`, and any contributor Skill point here rather
than restating the shared rules.

| Repository | Owns | Preflight source | Release source | Status |
|------------|------|------------------|----------------|--------|
| dcc-mcp/marketplace | Catalog metadata, immutable pins, catalog version | `AGENTS.md` build and test section | `docs/publishing-policy.md`, catalog attestation workflow | Pilot — this change |
| dcc-mcp/dcc-mcp-core | Rust/Python build, compatibility gates, release automation | Repository build instructions | Release Please configuration | Inventory only |
| dcc-mcp/dcc-mcp-cli | CLI packaging and tests | Repository build instructions | Repository release workflow | Inventory only |
| dcc-mcp/dcc-mcp-desktop | Application build and tests | Repository build instructions | Repository release workflow | Inventory only |
| A representative adapter | Host-specific Python and release layout | Repository build instructions | Repository release workflow | Inventory only |

## What each repository must keep local

- **Preflight command.** The single documented check a contributor runs before
  opening a pull request. Never copy a command from one repository into another.
- **Release trigger.** Who manages versions, tags, changelogs, and publishing,
  and which workflow performs it. Marketplace has no release automation; Core
  uses Release Please; other repositories document their own mechanism.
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
2. For each other repository, open a small pull request that replaces its
   restated rules with a link to the contract and adds its own preflight and
   release notes. Verify that repository's preflight locally.
3. Use one representative adapter as the cross-repository check before
   repeating the pattern elsewhere.
4. Do not change any repository's release configuration, workflow permissions,
   or automation as part of the rollout. Those stay with their maintainers.

Each batch lands independently and can be reviewed on its own. A repository is
not required to change its release process to adopt the shared contribution
contract.
