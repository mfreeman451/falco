## Context
The Falco sidecar publishes events to NATS JetStream. Secure JetStream clusters commonly rely on decentralized credentials (`.creds`), user JWT with NKey-based nonce signing, or NKey-only authentication. Without native support for these mechanisms, operators must maintain forks or custom wrappers.

## Goals / Non-Goals
- Goals:
  - Support JetStream authentication via `.creds` file, JWT + NKey seed, and NKey-only modes.
  - Keep existing auth modes backward compatible.
  - Ensure authentication material is sourced securely and never leaked in logs.
  - Provide deterministic config validation with actionable error messages.
- Non-Goals:
  - Replacing existing token/user-password auth paths.
  - Implementing NATS account provisioning or key lifecycle management.
  - Introducing dynamic secret rotation in this change.

## Decisions
- Decision: Introduce explicit auth modes with a one-of validation contract.
  - Rationale: Prevent ambiguous behavior when multiple credential inputs are configured.
- Decision: Prefer file-backed secret inputs for private material, with optional environment-backed fallbacks where already supported by sidecar config loading.
  - Rationale: Aligns with Kubernetes secret-mount patterns and reduces accidental exposure in process listings.
- Decision: Fail startup when auth configuration is invalid or required files cannot be read.
  - Rationale: Avoids silent fallback to weaker or unintended auth modes.
- Decision: Keep existing auth behavior untouched when advanced modes are not configured.
  - Rationale: Preserve compatibility for existing deployments.

## Risks / Trade-offs
- Configuration surface area increases, which can raise misconfiguration risk.
  - Mitigation: strict one-of validation and clear errors.
- Different NATS client libraries expose JWT/NKey APIs differently.
  - Mitigation: encapsulate auth option building behind a tested helper layer.
- Secret handling bugs could leak sensitive material.
  - Mitigation: centralized redaction helpers and log-focused regression tests.

## Migration Plan
1. Add new auth schema and keep existing fields valid.
2. Roll out docs and examples for advanced auth configurations.
3. Deploy in non-production environments and verify publish behavior per mode.
4. Migrate production clusters mode-by-mode with secret files mounted.
5. If issues occur, revert to previous auth mode by config-only rollback.

## Open Questions
- Should this change include first-class support for live credential rotation without process restart?
- Should auth mode/health be surfaced via metrics labels (non-sensitive only)?
