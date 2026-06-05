# AGENTS.md

This repository is currently a minimal placeholder (`README.md` only). There is no application code, dependency manifest, or service orchestration yet.

## Development

- Clone the repo and work from the repository root (`/workspace` in Cloud Agent VMs).
- When application code is added, document install, lint, test, and run commands here and in `README.md`.

## Cursor Cloud specific instructions

- **Update script**: No package manager or language runtime dependencies are defined in this repo yet. VM startup uses a no-op refresh (`true`).
- **Services**: None. No dev servers, databases, or Docker Compose stacks are configured.
- **Lint / test / build**: Not applicable until manifests and scripts exist (for example `package.json`, `Makefile`, or CI workflows).
- **Hello-world verification**: Confirm the repo is present (`git status`, read `README.md`). Once an app exists, replace this with an end-to-end flow (login, API call, or UI action) documented in this section.
