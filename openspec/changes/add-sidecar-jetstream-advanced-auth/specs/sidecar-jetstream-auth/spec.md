## ADDED Requirements

### Requirement: JetStream .creds File Authentication
The sidecar SHALL support NATS `.creds` file authentication for JetStream publishers.

#### Scenario: Publish events with a valid creds file
- **GIVEN** JetStream output is enabled and auth mode is set to `creds`
- **AND** a readable `.creds` file path is configured
- **WHEN** the sidecar starts and connects to NATS
- **THEN** the connection SHALL authenticate with the configured `.creds` file
- **AND** event publishing SHALL succeed for authorized subjects/streams

#### Scenario: Reject unreadable creds file
- **GIVEN** auth mode is `creds`
- **AND** the configured `.creds` file is missing or unreadable
- **WHEN** the sidecar initializes JetStream output
- **THEN** startup SHALL fail with a configuration/authentication error
- **AND** the error SHALL not include credential contents

### Requirement: JetStream JWT Authentication with NKey Signing
The sidecar SHALL support JWT authentication that signs server nonces with an NKey seed/private key.

#### Scenario: Authenticate with JWT and NKey seed
- **GIVEN** auth mode is `jwt`
- **AND** a JWT value/file and NKey seed value/file are configured
- **WHEN** the sidecar establishes a NATS connection
- **THEN** it SHALL provide the JWT to the server and sign nonce challenges with the configured NKey seed
- **AND** authorized event publishing SHALL succeed

#### Scenario: Reject incomplete JWT auth config
- **GIVEN** auth mode is `jwt`
- **AND** either JWT or NKey seed data is missing
- **WHEN** the sidecar validates configuration
- **THEN** it SHALL fail fast with an actionable validation error

### Requirement: JetStream NKey Authentication
The sidecar SHALL support NKey-only authentication for JetStream publishers.

#### Scenario: Authenticate with NKey seed
- **GIVEN** auth mode is `nkey`
- **AND** valid NKey identity and seed/private key material are configured
- **WHEN** the sidecar connects to NATS
- **THEN** it SHALL complete NKey authentication and publish events when authorized

#### Scenario: Reject malformed NKey material
- **GIVEN** auth mode is `nkey`
- **AND** NKey material is malformed or cannot be parsed
- **WHEN** the sidecar initializes authentication
- **THEN** startup SHALL fail with a non-sensitive parsing/authentication error

### Requirement: Authentication Configuration Validation
The sidecar SHALL enforce deterministic and mutually exclusive JetStream auth configuration.

#### Scenario: Reject multiple auth modes
- **GIVEN** configuration sets inputs for more than one JetStream auth mode
- **WHEN** configuration is loaded
- **THEN** the sidecar SHALL reject the configuration
- **AND** the error SHALL identify conflicting auth sections

#### Scenario: Preserve existing auth behavior when advanced auth is unset
- **GIVEN** advanced auth modes (`creds`, `jwt`, `nkey`) are not configured
- **WHEN** the sidecar starts with existing auth fields
- **THEN** it SHALL retain previous authentication behavior without breaking existing deployments

### Requirement: Sensitive Credential Handling
The sidecar SHALL protect sensitive JetStream authentication data in logs and diagnostics.

#### Scenario: Redact sensitive values
- **GIVEN** JWT, seed, or private key material is configured
- **WHEN** the sidecar emits logs, errors, or config debug output
- **THEN** sensitive values SHALL be redacted or omitted
- **AND** only non-sensitive metadata (such as auth mode) may be emitted
