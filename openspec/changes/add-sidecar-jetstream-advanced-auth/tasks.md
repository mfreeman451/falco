## 1. Implementation
- [ ] 1.1 Add JetStream auth configuration model for `creds`, `jwt`, and `nkey` modes.
- [ ] 1.2 Implement config validation so only one auth method is active and required fields are present.
- [ ] 1.3 Implement `.creds` file authentication in the JetStream client bootstrap path.
- [ ] 1.4 Implement JWT authentication with nonce-signing callback using an NKey seed.
- [ ] 1.5 Implement direct NKey authentication using seed/private material from file or environment.
- [ ] 1.6 Preserve backward compatibility for existing auth options and defaults.
- [ ] 1.7 Redact secrets from logs, errors, and debug dumps.

## 2. Verification
- [ ] 2.1 Add unit tests for config parsing/validation across supported and invalid combinations.
- [ ] 2.2 Add integration tests (or test harness cases) for publish success with each new auth mode.
- [ ] 2.3 Add negative tests for missing files, malformed credentials, and authentication failures.

## 3. Documentation
- [ ] 3.1 Document new auth fields and precedence rules.
- [ ] 3.2 Add deployment examples for Kubernetes secret-mounted files and environment variables.
- [ ] 3.3 Add upgrade notes describing compatibility and migration from existing auth configuration.
