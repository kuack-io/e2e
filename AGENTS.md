# Kuack E2E Tests

End-to-end test suite for Kuack using TypeScript, Playwright, Cucumber BDD, `@kubernetes/client-node`, and Allure reports.

## Architecture and Key Paths

- `features/agent/` - Gherkin specs for agent connection, disconnection, multiple agents, and UI interactions.
- `features/execution/` - Gherkin specs for `checker`, `c2w-examples`, fallback scheduling, lifecycle, mixed workloads, and multiple pods.
- `src/components/` - Page objects and Kubernetes/node/agent helpers.
- `src/step-definitions/` - Atomic and composite step definitions for `agent`, `node`, and `pod`.
- `src/framework/` - Cucumber world and hooks.
- `src/utils/` - Browser, Helm, Kubernetes, log, network, and pod builder utilities.
- `src/scripts/global-cleanup.ts`, `manifests/`, `scripts/` - Cluster cleanup and Minikube runner scripts.

## Cross-Repo Contracts

- Configured via `AGENT_URL`, `NODE_URL`, and `NODE_NAME` (invoked directly by `../devspace` via `devspace run e2e`).
- Tests assert live behavior of `../node`, `../agent`, `../helm`, `../checker`, and `../c2w-examples`. Update features and step definitions when UI selectors, WebSocket protocol messages, Helm defaults, or example image tags change.
- Test log streaming against Minikube, Kind, EKS, or GKE (not K3s).

## Development and Verification

- `make check` - Runs `format`, `lint`, `type-check`, and `audit`.
- `make test-local` / `make test-local-parallel` - Cleans cluster and runs Cucumber tests locally.
- `make test-minikube` - Runs tests inside Minikube.
- `make report` - Generates and opens the Allure report.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite (this repo) | `.` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
