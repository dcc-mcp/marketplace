# Contributing to DCC-MCP Marketplace

## Using an agent

If you ask an agent to prepare your contribution, tell it to use the
[dcc-mcp-contributor](docs/contributing/dcc-mcp-contributor/SKILL.md) Skill. It
guides commit titles, the local preflight, and the pull request template. It is
optional: you can complete every step below without it. Shared rules live in
one place, the [public contribution contract](docs/contributing/public-contribution-contract.md);
this file keeps only this repository's specific rules.

## Adding a skill entry

1. Fork this repository.
2. Copy the entry from [`examples/custom-studio-marketplace.json`](examples/custom-studio-marketplace.json), then replace every `my-studio` value.
3. Add the completed object under `skills[]` in `marketplace.json`; preserve `schemaVersion: "1"`.
4. Pin a Git source to its complete 40-character commit SHA. The pin must resolve in the source repository; it need not remain a branch or tag tip.
5. Declare every installable skill directory in `source.skillRoots`.
6. Run the local preflight through [vx](https://github.com/vx-org/vx)
   (Python 3.12 matches CI):

   ```bash
   vx uv run --python 3.12 --with jsonschema python scripts/validate_marketplace.py all
   ```
7. Open a PR with:
   - Entry diff
   - Link to the skill repo
   - One-line test note (`dccmcp marketplace install …` expected path)

## Entry checklist

- [ ] `name` is unique and kebab-case
- [ ] `description` explains agent-facing value in one sentence
- [ ] `dcc[]` lists every supported host (do not default to Maya-only)
- [ ] `tags` include `domain` or `infrastructure` per DCC-MCP skill taxonomy
- [ ] `minCoreVersion` matches the lowest tested dcc-mcp-core release
- [ ] `source.url` points to the canonical Git repo
- [ ] Official `source.ref` is a complete immutable commit SHA, never a branch name
- [ ] Official `source.skillRoots` lists only relative directories containing the intended `SKILL.md` files
- [ ] Entry is an optional extension, not a skill already bundled with its DCC adapter
- [ ] `assetContract: "descriptor-v1"` entries declare `asset_descriptor`, `source_url`, and a license field in pinned `tools.yaml`
- [ ] `requires.env` / `requires.bins` declared when the skill needs secrets or binaries
- [ ] `examplePrompts` holds at least one natural-language prompt (see the [prompt contract](docs/prompt-contract.md))
- [ ] `recovery` and `undo` declared when `category` is `Skills`, `Studio`, or `Infrastructure`
- [ ] Every declared `source.skillRoots` directory contains a valid `SKILL.md` and any referenced `tools.yaml`

## Custom marketplace sources

Studios can publish a catalog and register its GitHub source:

```bash
dccmcp marketplace add my-studio/dcc-marketplace
```

Start from [`examples/custom-studio-marketplace.json`](examples/custom-studio-marketplace.json).
Custom catalogs may use a release tag, but should still declare `source.skillRoots` so the
installer never discovers unrelated repository content.

Validate a custom catalog with the same checker used by this repository:

```bash
vx uv run --python 3.12 --with jsonschema python scripts/validate_marketplace.py all --catalog ./marketplace.json
```

Merge rules (implemented in CLI):

1. Official `dcc-mcp/marketplace` is always registered unless explicitly disabled.
2. Custom sources append entries; duplicate names resolve to the first configured source. With default configuration this means official entries win.
3. Do not rely on name collisions for overrides. Publish studio packages in a namespace such as `studio-maya-rig-tools`, or explicitly disable the default source for an isolated catalog.

## Version bumps

This repository has no version automation; maintainers manage the catalog
`version` and publish it. Three numbers move independently:

- **Catalog version** (`version` in `marketplace.json`) — the registry's own release.
- **Plugin version** — the third-party package's own SemVer, declared upstream.
- **`minCoreVersion`** — the lowest dcc-mcp-core release actually tested.

Bump the catalog version as follows:

- Patch: fix metadata typos, update `source.ref` pin, fill in prompt contract fields
- Minor: add or remove an installable skill entry
- Major: breaking schema changes (coordinate with dcc-mcp-core release)

**Pin-only maintenance example.** When a maintainer only replaces an immutable
`source.ref` with a newer commit and nothing else changes, bump the catalog
**patch** version: `1.19.0` → `1.19.1`. The plugin's SemVer stays the same (the
package content was not republished), and `minCoreVersion` stays at the lowest
Core release actually verified against the new pin — do not raise it merely
because the pin is newer. Contributors prepare the metadata draft; maintainers
own the version bump and publication. See the
[pin-only worked example](docs/contributing/dcc-mcp-contributor/examples/first-contribution.md#pin-only-maintenance--three-versions-one-change)
and the [public contribution contract](docs/contributing/public-contribution-contract.md).
