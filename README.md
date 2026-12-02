# DCC-MCP Marketplace

[Browse Marketplace](https://dcc-mcp.github.io/marketplace) ·
[Showcase](https://dcc-mcp.github.io/showcase) ·
[For Agents](https://dcc-mcp.github.io/agents) ·
[Ecosystem](https://dcc-mcp.github.io/ecosystem) ·
[Core docs](https://dcc-mcp.github.io/dcc-mcp-core/)

Official plugin, bundle, and skill registry for the
[DCC-MCP](https://dcc-mcp.github.io/) ecosystem.

Discover, install, and upgrade DCC-MCP packages through **`dccmcp`**. The
`dcc-mcp-cli` executable remains a compatibility alias. Metadata lives in this
repo; implementations live in their own Git repositories.

The [public Marketplace](https://dcc-mcp.github.io/marketplace) reads this
catalog and lets people search by workflow, package, category, or DCC. The
[Showcase](https://dcc-mcp.github.io/showcase) pairs real outputs with copyable
agent prompts; the website never installs software or changes a local machine.

## Design references

- [ClawHub](https://github.com/openclaw/clawhub) — skill registry + CLI install/update/pin flows
- [Codex marketplace metadata](https://developers.openai.com/codex/plugins/build#marketplace-metadata) — curated catalog JSON, multi-source `marketplace add`, git-backed entries

## Install layout

Installed skills land in a host-specific or shared discovery root:

```text
~/.dcc-mcp/marketplace/<dcc-or-any>/<name>/
```

Multi-skill packages install each Skill into that discovery root and keep one
package manifest under `~/.dcc-mcp/marketplace/<dcc-or-any>/.packages/<name>/` so the
whole bundle updates and uninstalls as one unit.

Example:

```text
~/.dcc-mcp/marketplace/any/dcc-asset-polyhaven/
```

Multi-host and host-neutral entries install once under `any`. To ask matching
running adapters to re-scan their skill paths, add `--reload` to the install
command; installation alone does not trigger a reload.
Base skills bundled with a DCC adapter are already available; the marketplace is for optional
extensions, asset providers, and studio tools. See the [migration guide](docs/bundled-skill-migration.md)
if an older marketplace copy of a bundled skill is installed.

## CLI

**`dccmcp`** is the primary marketplace interface. The Gateway Admin panel
uses the same marketplace service, so both surfaces share catalog and install
behavior.

Install the standalone CLI using the [CLI repository guide](https://github.com/dcc-mcp/dcc-mcp-cli)
before running these examples. Older installations may provide only the
`dcc-mcp-cli` compatibility command.

```bash
# Register marketplace sources (official + custom)
dccmcp marketplace add dcc-mcp/marketplace
dccmcp marketplace add my-studio/dcc-marketplace
dccmcp marketplace list

# Discover
dccmcp marketplace search --query polyhaven --dcc maya
dccmcp marketplace inspect dcc-asset-polyhaven

# Install / upgrade / remove
dccmcp marketplace install dcc-asset-polyhaven --dcc maya --reload
dccmcp marketplace update --all
dccmcp marketplace list-installed
dccmcp marketplace uninstall dcc-asset-polyhaven --dcc maya
```

Default official source URL:

```text
https://raw.githubusercontent.com/dcc-mcp/marketplace/main/marketplace.json
```

Environment overrides:

| Variable | Purpose |
|----------|---------|
| `DCC_MCP_MARKETPLACE_SOURCES` | Comma-separated extra catalog URLs or `owner/repo` shorthands |
| `DCC_MCP_MARKETPLACE_INSTALL_ROOT` | Override install root (default `~/.dcc-mcp/marketplace`) |

## Catalog provenance

Every `marketplace.json` revision on `main` receives a GitHub Artifact
Attestation signed through the public Sigstore service. The attestation binds
the exact catalog SHA-256 to this repository and
`.github/workflows/attest-catalog.yml`; no long-lived signing key is stored.

Verify a downloaded catalog before consuming it outside DCC-MCP:

```bash
gh attestation verify marketplace.json --repo dcc-mcp/marketplace
```

## Catalog format

Primary index: [`marketplace.json`](marketplace.json)

JSON schema: [`schemas/marketplace-v1.schema.json`](schemas/marketplace-v1.schema.json)

Each skill entry includes:

- Identity: `name`, `description`, `version`, `maintainer`
- Targeting: `dcc[]`, `tags[]`, `category`, `minCoreVersion`
- Source: `source.type` (`git` | `zip`), `source.url`, `source.ref` or `source.sha256`, and `source.skillRoots`
- Optional package shape: `package.format` (`agent-plugin` | `skill-bundle`)
  and the displayed `package.skills[]` component names.
- Policy: `policy.installation` (`available` | `installed_by_default` | `not_available`)
- Declarative runtime requirements: `requires.env`, `requires.bins`,
  `requires.python`, and `requires.skills`. The marketplace reports them but
  never installs or resolves them.
- Optional `showcase` points to one repository-relative 16:9 PNG, JPEG, WebP,
  AVIF, or animated GIF. Marketplace clients resolve it against the same
  immutable `source.ref`; do not use mutable CDN URLs.
- Agent-facing prompt contract: `examplePrompts[]` (required on every entry),
  plus `recovery[]` and `undo` (required on `Skills`, `Studio`, and
  `Infrastructure` entries). See the [prompt contract](docs/prompt-contract.md).

Official entries use a full 40-character Git commit in `source.ref`. The CLI records that
resolved commit in local install state, so an update can be detected even when an entry's
semantic version is unchanged. Branch names such as `main` are intentionally not accepted
in the official catalog; use an immutable commit pin and publish a new catalog version to
roll out a newer package revision.

Official entries also declare every installable directory in `source.skillRoots`. The CLI
installs only those directories, keeping repository examples and development-only skills out
of users' local skill paths. CI verifies that each declared root contains a `SKILL.md` at the
pinned revision.

### Agent Plugins and bundles

An `agent-plugin` follows [Agent Plugins 1.0](https://agent-plugins.org/specification):
the source root contains `plugin.json`, and Skills are immediate children of
`skills/`. The DCC-MCP client currently installs the Skill components and
ignores optional `mcp.json`; DCC adapters already provide the runtime MCP path.

A `skill-bundle` is the existing DCC-MCP multi-Skill layout selected by more
than one `source.skillRoots` entry. Use it for packages that already share one
release, compatibility, and uninstall boundary. Do not combine Skills merely
because they share a repository or category; keep independently versioned,
credentialed, or optional workflows installable on their own.

Every Monday, the `marketplace-freshness` workflow reports official source branches with newer
commits. It never changes a pin automatically; maintainers review the source, then publish a new
catalog version and immutable commit pin.

The `marketplace-source-refresh` workflow can prepare that review as a draft PR with refreshed
pins and one catalog patch bump. It never auto-merges or chooses an individual skill version.

## Publishing a skill

1. Copy [`examples/custom-studio-marketplace.json`](examples/custom-studio-marketplace.json) and
   replace its placeholder identity, source, and `source.skillRoots` values.
2. Create a skill repo with a valid `SKILL.md` + `tools.yaml` at the declared root.
3. Open a PR adding the completed entry to `marketplace.json`.
4. CI validates the JSON schema, metadata policy, source URL, immutable Git pin, and declared
   skill-root layout.
5. After merge, users can `marketplace install <name>`.

See [CONTRIBUTING.md](CONTRIBUTING.md).

New entries must ship `examplePrompts`, and `Skills` / `Studio` / `Infrastructure`
entries must also ship `recovery` and `undo`; see the
[prompt contract](docs/prompt-contract.md).

Asset-provider authors: follow the [asset descriptor handoff guide](docs/asset-descriptor-contract.md)
to keep download, licensing, attribution, and DCC import responsibilities separate. For original,
license-safe README renders, use the [showcase guide](docs/readme-showcase-guide.md).
For a ready-to-test game demo stack and deferred providers, see the
[game demo asset coverage](docs/game-demo-asset-coverage.md).

## Relationship to dcc-mcp-core

| Component | Role |
|-----------|------|
| **This repo** | Curated marketplace metadata (what can be installed) |
| **Skill repos** | Actual `SKILL.md` packages (what gets cloned) |
| **dcc-mcp-cli** | Search, install, update, list-installed |
| **dcc-mcp-core gateway** | `gateway://catalog` may mirror this index read-only; install stays CLI-first |

Legacy `dcc-mcp-core/dcc-mcp-catalog.yml` will redirect to this repo over time.
