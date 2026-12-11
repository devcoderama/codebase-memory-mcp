# Muse

Muse is Meta's personal AI agent. It has **no local MCP client config file**
(no `mcp.json`, no `muse` CLI, no `~/.muse` home directory), so the
installer cannot detect it or write an MCP configuration for it — and this
fork does not pretend otherwise. Muse uses the same binary through **one-shot
CLI calls**, the same route the Pi client uses (see `src/cli/client_adapter.c`,
`cbm_client_adapter_pi`).

## Install

Build from source (works today; the fork has no release binaries yet — see
[Releasing](#releasing) below):

```bash
git clone https://github.com/devcoderama/codebase-memory-mcp.git
cd codebase-memory-mcp
scripts/build.sh --version v0.13.0   # produces build/c/codebase-memory-mcp
```

Or, once the fork's first release exists, install the binary for your
platform from the
[latest release](https://github.com/devcoderama/codebase-memory-mcp/releases/latest)
(see `install.sh` / `install.ps1`).

Put the binary on `PATH`, e.g. `~/.local/bin/codebase-memory-mcp`.

## Start the daemon and index a repo

```bash
codebase-memory-mcp daemon start
echo '{"repo_path": "/abs/path/to/repo", "name": "my-repo"}' \
  | codebase-memory-mcp cli --json index_repository
```

## Query from the shell

Every MCP tool is callable one-shot. Arguments are one JSON object on stdin;
the result is one JSON object on stdout (the last parseable line — earlier
lines are daemon logs):

```bash
# which projects are indexed
echo '{}' | codebase-memory-mcp cli --json list_projects

# index health
echo '{}' | codebase-memory-mcp cli --json index_status

# find a symbol and its callers
echo '{"project": "my-repo", "name_pattern": ".*DurationRule.*"}' \
  | codebase-memory-mcp cli --json search_graph

# who calls X / what does X call
echo '{"project": "my-repo", "function_name": "apply_duration_rule", "direction": "both", "depth": 3}' \
  | codebase-memory-mcp cli --json trace_path

# what would a local change affect
echo '{}' | codebase-memory-mcp cli --json detect_changes
```

Tool names and arguments are identical to the 17 MCP tools documented in
[README.md](../README.md#mcp-tools) and in the installed skill
(`~/.agents/skills/codebase-memory/SKILL.md`, section “Calling via CLI”).

## How Muse itself uses it

Muse reaches MCP servers through a CLI binary plus a connector document
(see the `custom-connector-setup` skill in Muse). A thin wrapper around
`codebase-memory-mcp cli --json <tool>` — one process per call, JSON in on
stdin, JSON out on stdout — is the connector. The wrapper lives next to the
Muse installation that uses it, not in this repo: there is no user-side Muse
config file this repo could install into.

## What Muse cannot do with this server

- **No native MCP attach**: Muse cannot speak JSON-RPC over stdio to the
  server directly; every call is a one-shot CLI spawn. Latency is one process
  spawn per call, not a persistent session.
- **No hooks/subagents**: the installer writes hooks and three tier agents
  (Scout/Verify/Auditor) for clients that support them. Muse gets the shared
  skill and this document only; the three evidence tiers (Scout / Verify /
  Auditor) still apply as a working discipline — see the skill's
  “Evidence Tiers” section.
- **No auto-detection**: `install --clients=muse` does not exist. If a
  future Muse release adds a local MCP config file, the installer registry
  (`src/cli/agent_clients.{c,h}`, Pi as the template) is where support lands.

## Releasing

This fork's first release is what makes the binary install path work. The
release workflow (`.github/workflows/release.yml`) is triggered by
`workflow_dispatch` (with a `version` input such as `v0.13.0`) or by the
Mon/Thu schedule for release candidates. See the release-readiness notes in
the repo's release documentation before tagging.
