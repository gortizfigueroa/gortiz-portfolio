# Spec Delta

## MODIFIED Requirements

### Requirement: CI builds PRs without secrets and deploys only trusted code
Application pull requests SHALL run build/lint/typecheck without secrets or deployment credentials. Trusted application CI on `main` SHALL publish the immutable image and request a platform release without fetching a kubeconfig. The platform deploy job SHALL fetch the kubeconfig at runtime into a private temp dir outside its checkout and clean it up on all exit paths.

#### Scenario: PR from a fork
- **WHEN** a fork opens a pull request in the application repository
- **THEN** the workflow builds and tests but cannot read deployment credentials, request a trusted release, or deploy

#### Scenario: Main push deploy
- **WHEN** a commit lands on the application repository's `main` branch and the build succeeds
- **THEN** application CI publishes the image digest and sends only the registered release metadata to the platform without applying manifests or fetching cluster credentials

#### Scenario: Platform accepts the release
- **WHEN** the protected platform deployment path validates the release request
- **THEN** it fetches the kubeconfig, applies the platform-owned portfolio configuration with the requested digest, waits for rollout, performs verification, and cleans up credentials
