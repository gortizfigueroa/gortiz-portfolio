# Spec Delta

## ADDED Requirements

### Requirement: Application repositories have no cluster deployment credentials
Cluster deployment credentials and their retrieval tooling SHALL be removed from application repositories. Release-request credentials SHALL NOT authorize OpenStack, Barbican, Infomaniak KaaS, or Kubernetes operations.

#### Scenario: Portfolio credential audit
- **WHEN** the portfolio repository, its workflows, and its GitHub Actions secrets and variables are audited after extraction
- **THEN** they contain no kubeconfig, OpenStack or Infomaniak cluster-deployment credential, kubeconfig retrieval or installation tooling, or direct cluster deployment path

#### Scenario: Release integration is misused
- **WHEN** the portfolio release-request integration is used in an attempt to access Barbican, change the KaaS IP filter, or call the Kubernetes API
- **THEN** it has no credentials or authorization for those operations and can only request the permitted platform release action

## MODIFIED Requirements

### Requirement: Repository contains no kubeconfig secret material
The application and platform repositories SHALL NOT contain the kubeconfig, its client key, client certificate, CA private material, or any copy of them, in their working trees, git history, or generated artifacts.

#### Scenario: Fresh clone audit
- **WHEN** fresh clones of the application and platform repositories are searched for kubeconfig contents, including the server address as configured host and client certificate/key payloads
- **THEN** no match is found

#### Scenario: Accidental add attempt
- **WHEN** a developer attempts to `git add` a kubeconfig-style file (e.g. `*-kubeconfig`, `*.kubeconfig`, `kubeconfig`) in either repository
- **THEN** git ignores the file or requires explicit `git add -f` with a visible warning

### Requirement: Kubeconfig stored in Barbican as the system of record
The full kubeconfig SHALL be stored as one Barbican secret in the project that owns the cluster. The platform repository SHALL reference it only by non-secret metadata: secret name, region, auth URL, and application credential identifiers.

#### Scenario: CI fetches the kubeconfig
- **WHEN** the platform CI deploy job starts
- **THEN** it authenticates to the key-manager service with the application credential and retrieves the kubeconfig payload at runtime, without the payload appearing in logs, caches, artifacts, or the application repository

### Requirement: CI application credential is least-privilege on OpenStack
The application credential used by platform CI SHALL be restricted to read-only Barbican operations on the specific secret and endpoints required for discovery, via role `observer`/`creator` with explicit access rules. Platform GitHub Actions secrets SHALL contain only the credential ID, its secret, and the auth URL. Retrieving the kubeconfig grants cluster-admin on Kubernetes regardless of OpenStack scoping.

#### Scenario: Access rule enforcement
- **WHEN** the platform application credential attempts an unrelated API operation, such as writing to another service or reading a different secret
- **THEN** the operation is denied

#### Scenario: GitHub secret audit
- **WHEN** the platform repository's GitHub Actions secrets and variables are listed
- **THEN** they contain credential references only, no kubeconfig material

### Requirement: Documented exposure acceptance
The platform repository documentation SHALL record that the current kubeconfig private key was printed into an AI-session transcript and that the owner chose to keep it instead of rotating, with the rotation runbook referenced as the remediation path.

#### Scenario: New contributor reads docs
- **WHEN** a new platform operator reads the deployment documentation
- **THEN** the credential-exposure risk and the rotation option are explicitly documented
