# 0001. Upgrade rmcp for MCP Protocol Updates

Date: 2026-08-01

## Status

Accepted

## Context

The DBAPI MCP sidecar depends on the Rust `rmcp` SDK for server handler types,
tool routing, stdio transport, and streamable HTTP transport.

The MCP specification continues to evolve, including the 2026-07-28 update. This
project should avoid carrying local protocol compatibility shims unless the SDK
does not expose a required behavior.

## Decision

Upgrade `rmcp` from the 1.x line to `3.1.0`, the current crates.io release
resolved during this change.

Keep protocol handling inside `rmcp` and restrict project-local changes to the
types required by the public SDK API:

- `Resource` replaces the previous raw resource builder.
- Prompt messages use the shared `Role` type.
- Resource and prompt handlers return the SDK response enums that support
  model-requested tool/result flows.

## Consequences

The MCP sidecar tracks the current Rust SDK behavior instead of duplicating
protocol details in application code.

Future protocol upgrades should first try an SDK upgrade plus compile-driven API
adjustments. Local protocol workarounds need a separate ADR if they become
necessary.
