# Change: Add Advanced NATS JetStream Authentication for Falco Sidecar

## Why
Organizations running NATS JetStream commonly require authentication mechanisms beyond basic token or user/password credentials. Falco sidecar deployments need first-class support for `.creds` files, JWT-based auth, and NKey auth to connect to secured JetStream clusters without custom patches.

## What Changes
- Add configuration support for JetStream auth modes: `.creds` file, JWT + NKey seed signing, and direct NKey auth.
- Define clear, mutually exclusive auth configuration semantics and fail-fast validation for invalid combinations.
- Extend JetStream connection logic to initialize the NATS client with mode-specific auth callbacks/options.
- Ensure sensitive values (JWTs, seeds, private keys) are never logged or exposed in diagnostics.
- Add docs and examples for Kubernetes secret mounting and env/file-based configuration patterns.
- Add unit and integration coverage for successful authentication and failure paths for each new mode.

## Impact
- Affected specs: `sidecar-jetstream-auth`
- Affected code:
  - Falco sidecar JetStream output/auth configuration parsing
  - Falco sidecar NATS connection initialization
  - Sidecar docs/examples and chart values for secret wiring
  - Test suites for JetStream output/auth
