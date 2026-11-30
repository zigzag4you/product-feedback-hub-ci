# Product Feedback Hub — CI

This public repository contains CI orchestration only. The application/service source remains in the private repository:

- Source: `zigzag4you/product-feedback-hub` (private)
- Tested branch: `implementation/shared-intake-service-v1`
- Workflow: `.github/workflows/test-intake-service.yml`

## One-time repository setup

Create a **fine-grained personal access token** with:
- Resource owner: `zigzag4you`
- Repository access: only `product-feedback-hub`
- Repository permissions: **Contents: Read-only**
- No other repository permissions.

Add it to this repository as an Actions secret named:

`PRIVATE_REPO_READ_TOKEN`

Never put this token in source files, workflow inputs, the application, logs, artifacts, or Git configuration. The workflow disables persisted checkout credentials.

## Run integration tests

1. Open **Actions → Shared intake service integration tests**.
2. Select **Run workflow**.
3. Supply the exact 40-character commit SHA from `implementation/shared-intake-service-v1`.
4. The workflow checks out that exact commit and verifies it is an ancestor of the intended implementation branch before running tests.

The current branch head at initial setup is:

`9ae9c804ac72f572cc3b6fe4f8fe970cb5b17bac`

The workflow uses the standard `ubuntu-latest` GitHub-hosted runner in this public repository. It is manual-only, creates an ephemeral PostgreSQL 16 service, uses synthetic test-only keys, and uploads no artifacts.

**Security boundary:** this repository must not contain private source code, internal project documents, real user reports, production credentials, or source-bearing artifacts. Do not change the source repository's visibility.
