# gsd-graph 0.4.0 for Codex via Harness

This branch is the Git distribution for marketplace clients that resolve
exact npm dependencies with lifecycle scripts disabled and generate project
settings before Codex starts. Run from a trusted project root. Review the
commands in [hooks/hooks.json](hooks/hooks.json) before approving them.

SessionStart installs the Graph Git hook and synchronizes the configured corpus. The required stdio MCP server reads the project store from the working directory. Use a project with an existing `.gsd-graph/config.json`.

## Rebuild and verify

1. Download `npm pack @opengsd/gsd-graph@0.4.0 --ignore-scripts`. Verify
   the archive's SHA-512 and the release commit against
   [upstream-release.json](upstream-release.json) and the registry.
2. Copy the package's `skills/` and `LICENSE` unchanged. The CLI and runtime
   come from the dependency declared in `package.json`. Keep that version
   equal to the archive version.
3. Review the fork's manifests and hooks, then test a clean install and a
   second session. Keep project configuration and user trust outside this
   distribution.

The upstream proposal is developed on `feat/codex-marketplace-npm`.
It targets a self-contained npm installation and has a different launch
contract from this Git distribution.
