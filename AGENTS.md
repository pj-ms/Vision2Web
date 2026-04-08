# Vision2Web Agent Notes

## Core Principle

This repository is maintained as an add-on over upstream-supported behavior.
Prefer additive, isolated changes over broad refactors. Follow the open-closed
principle: extend existing behavior instead of rewriting upstream-supported
paths.

Direct user requests override these defaults.

## Scope

This guidance applies to upstream-integration surfaces: provider adapters, auth
flows, CLI-runtime wiring, and command construction. It does not apply to
benchmark logic, evaluation logic, dataset tooling, or docs-only changes.

## Working Style

- Layer new integrations on top of existing behavior; don't replace working paths.
- External helper packages (e.g. `coding-cli-runtime`) may provide metadata and
  CLI orchestration, but should not take ownership of repo behavior unless the
  user explicitly asks.
- Keep changes small enough that they are easy to rebase or drop if upstream
  adds its own support.

## Validation

Run `uv run pytest tests/ -v` after changes to adapter, CLI, or config code.

## When To Pause

Ask before:
- taking over an existing upstream-supported path
- introducing a new abstraction that all current flows must go through
- making auth or provider behavior non-backward-compatible
