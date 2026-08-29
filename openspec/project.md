# Project Context

## Purpose
Falco is a cloud-native runtime security tool for Linux systems. Its goal is to detect suspicious or policy-violating behavior in real time by processing kernel and plugin events, evaluating them against rules, and emitting alerts/metrics to downstream systems (SIEM, data lake, observability stacks).

## Tech Stack
- Core languages: C++17 (primary), C, CMake, shell scripting, YAML
- Build system: CMake (minimum 3.5.1), GNU Make helpers
- Core architecture components:
  - `userspace/engine`: rule engine (`falco_engine` static library)
  - `userspace/falco`: Falco application (`falco_application` + `falco` executable)
  - `falcosecurity/libs`: external dependency providing libscap/libsinsp and driver integrations
- Event/driver support: modern eBPF (default on Linux), legacy `kmod`/`bpf` driver flows
- Major bundled/system deps used by Falco: OpenSSL, curl, c-ares, yaml-cpp, nlohmann-json, cxxopts, TBB, zlib, valijson
- Testing and quality: GoogleTest, pre-commit, cppcheck, CodeQL, GitHub Actions CI

## Project Conventions

### Code Style
- Formatters are authoritative:
  - `clang-format` v18.1.8 for `.c/.h/.cpp`
  - `cmake-format` v0.6.13 for `.cmake`/`CMakeLists.txt`
- Use repo configs: `.clang-format` and `.cmake-format.json`
- Recommended local enforcement uses `pre-commit` hooks from `.pre-commit-config.yaml`
- Naming conventions from `Contributing.md`:
  - Class members prefixed with `m_`
  - Globals prefixed with `g_`
  - Lowercase snake_case for functions/variables
- DCO sign-off is required for commits (`git commit -s` or prepare-commit-msg hook)

### Architecture Patterns
- Keep a clear separation between:
  - Runtime detection engine (`userspace/engine`)
  - Application orchestration/config/output (`userspace/falco`)
  - Kernel/event capture capabilities delegated to `falcosecurity/libs` and drivers
- Rules are YAML-driven and loaded at runtime; default rules are installed from Falco rules artifacts, with local overrides in `falco_rules.local.yaml` and `rules.d/`
- Event-source extensibility is plugin-oriented; Falco supports multiple event sources beyond syscalls
- Linux-specific capabilities (driver handling, HTTP outputs, webserver, some plugins) are conditionally compiled
- Favor compatibility-oriented modularity: core Falco repo plus dedicated upstream repos (`libs`, `rules`, `plugins`, `falcoctl`, `charts`)

### Testing Strategy
- Unit tests are built with GoogleTest as `falco_unit_tests` when `-DBUILD_FALCO_UNIT_TESTS=ON`
- Typical local test build enables:
  - `-DCREATE_TEST_TARGETS=ON`
  - `-DBUILD_FALCO_UNIT_TESTS=ON`
  - plus needed driver/modern BPF options for broader coverage
- CI covers x86_64 and aarch64 package build/test workflows
- CI includes formatting checks (`pre-commit run --all-files`), static analysis (`cppcheck`), and security scanning (CodeQL)
- Engine compatibility is guarded in CI by checksum/version checks against `userspace/engine/falco_engine_version.h`
- Regression testing beyond this repo lives in `falcosecurity/testing`

### Git Workflow
- Main development branch is `master`
- Release branches follow `release/M.m.x` naming for release prep and patch flows
- Contributions are PR-driven and use `.github/PULL_REQUEST_TEMPLATE.md`
- PRs should include:
  - `/kind` and `/area` labels in template format
  - release-note block content (or `NONE` when no user-facing change)
- DCO sign-off is mandatory for upstream contributions

## Domain Context
- Falco monitors runtime behavior (primarily syscall and plugin event streams) and matches events against security rules
- Detection quality depends on rule semantics, event-source support, and state tracking in the engine
- Falco enriches events with container/Kubernetes metadata and supports multiple output channels (stdout, file, syslog, HTTP/program, webserver/metrics)
- The engine is stateful and throughput-sensitive; behavior and performance are tied closely to syscall/event selection and ruleset content

## Important Constraints
- Cross-platform build exists, but Linux is the primary operational target for full runtime-security functionality
- modern eBPF support is Linux-only and not available in `MINIMAL_BUILD`
- Static musl builds currently do not support dynamically loaded plugins
- Legacy `kmod`/`bpf` drivers require kernel-specific compatibility/artifacts; modern BPF has kernel/BTF prerequisites
- Engine checksum/version discipline must be preserved when rule fields/events/schema compatibility changes
- Security and integrity are first-class concerns: signed-off commits (DCO), CI security scanning, and checksum-pinned artifacts in build scripts
- Licensing is Apache 2.0 (`COPYING`/`LICENSE`)

## External Dependencies
- Core upstream repositories:
  - `falcosecurity/libs`
  - `falcosecurity/rules`
  - `falcosecurity/plugins`
  - `falcosecurity/falcoctl`
  - `falcosecurity/charts`
- Artifact endpoints:
  - Falco rules and drivers from `download.falco.org`
  - GitHub Releases for Falco and related project components
- Build/runtime libraries (bundled or system-linked depending on flags): OpenSSL, curl, c-ares, yaml-cpp, nlohmann-json, cxxopts, TBB, zlib, valijson
- CI/CD and project automation: GitHub Actions workflows for format, build/test, static analysis, release, and security checks
