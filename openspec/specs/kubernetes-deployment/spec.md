# kubernetes-deployment Specification

## Purpose

Deploy the portfolio application to the `pck-cputeag` cluster from a public GitHub repository: built into a public-but-verifiable container image on ghcr.io, applied via kubectl with the runtime-fetched kubeconfig, and served by a ClusterIP backend behind controlled shared public routing for `guillermo-ortiz.com` and `guillermoortiz.es`, with localhost port-forward retained for private verification.

## Requirements

### Requirement: Multi-stage reproducible build
The app SHALL be built by a multi-stage Dockerfile that produces an nginx image serving the static `dist/` output, and the build context SHALL exclude secret-like files (kubeconfig patterns, `.env*`, `*.kubeconfig`) via `.dockerignore` and explicit copy paths.

#### Scenario: Clean build context
- **WHEN** `docker build` is run in the repository
- **THEN** the image contains only the built assets and nginx configuration, no kubeconfig or environment files

#### Scenario: Local image works
- **WHEN** the built image is run locally
- **THEN** the portfolio is served on HTTP without external dependencies

### Requirement: Image published to GHCR with verified anonymous pullability
The CI workflow SHALL push the image to ghcr.io tagged with the commit SHA, and the plan SHALL verify (or document how to verify) that anonymous pulls succeed if anonymous access is desired; deployments SHALL reference the image by digest rather than a mutable tag.

#### Scenario: Digest-based deploy
- **WHEN** the deploy step applies manifests
- **THEN** the pod spec references the ghcr.io image by `sha256:` digest

#### Scenario: Package visibility check
- **WHEN** the GHCR package is created after the first push
- **THEN** its visibility is checked/set so the cluster can pull it, and anonymous pullability is verified if public access is enabled

### Requirement: Manifests deploy a single lightweight replica privately
The Kubernetes manifests SHALL create a dedicated namespace, a single-replica Deployment with resource requests/limits and liveness/readiness probes, and a ClusterIP Service whose only public access is through controlled shared routing.

#### Scenario: Successful rollout
- **WHEN** the deploy job applies the manifests
- **THEN** the rollout completes within a bounded timeout and the pod becomes Ready

#### Scenario: Private-only exposure
- **WHEN** only the application manifests are applied without shared routing
- **THEN** the Service type is ClusterIP and the app is reachable only via localhost-bound port-forward

#### Scenario: Controlled public exposure
- **WHEN** the application and shared routing manifests are applied
- **THEN** the Service remains ClusterIP with no NodePort and is publicly reachable only through the shared Gateway

### Requirement: CI builds PRs without secrets and deploys only trusted code
Pull requests SHALL run build/lint/typecheck without any secrets or deployment credentials; deployment SHALL occur only from pushes to `main` (trusted context), with the kubeconfig fetched at runtime into a private temp dir outside the checkout and cleaned up on all exit paths.

#### Scenario: PR from a fork
- **WHEN** a fork opens a pull request
- **THEN** the workflow builds and tests but cannot read deployment secrets and does not deploy

#### Scenario: Main push deploy
- **WHEN** a commit lands on `main` and the build succeeds
- **THEN** the deploy job fetches the kubeconfig, applies manifests, waits for rollout, and cleans up

### Requirement: CI runner apiserver access is temporary
The deploy job SHALL allow only its detected runner host in the KaaS IP filter, SHALL preserve all existing entries, and SHALL remove exactly that host on success and failure; failed removal SHALL fail the job.

#### Scenario: Successful deployment cleanup
- **WHEN** a hosted runner completes deployment
- **THEN** its single-host filter is absent afterward and every pre-existing filter remains

#### Scenario: Failed deployment cleanup
- **WHEN** deployment fails after the runner filter is added
- **THEN** cleanup removes that host or fails the job with a visible error

### Requirement: Deploy concurrency, timeout, and rollback are defined
Concurrent deploys SHALL be serialized (e.g. concurrency group), the rollout wait SHALL have a bounded timeout, and the documented rollback procedure SHALL allow re-deploying the previous digest.

#### Scenario: Broken deploy
- **WHEN** a rollout fails and the job times out
- **THEN** the previous working digest can be re-applied following the documented rollback procedure

### Requirement: Deployment verification through private and public paths
Deployment verification SHALL retain the localhost port-forward smoke test and, once public routing is enabled, verify the deployed application through both `.com` HTTPS hostnames and both `.es` HTTPS hostnames.

#### Scenario: Private smoke test succeeds
- **WHEN** a deployment finishes its rollout
- **THEN** a localhost port-forward request to the ClusterIP Service returns HTTP 200 and the portfolio HTML

#### Scenario: Public test succeeds
- **WHEN** public routing and production DNS are active
- **THEN** `guillermo-ortiz.com`, `www.guillermo-ortiz.com`, `guillermoortiz.es`, and `www.guillermoortiz.es` each return the deployed portfolio HTML over HTTPS with valid certificates, and `/og-image.png` plus the CV asset are reachable through every hostname

#### Scenario: Public verification fails
- **WHEN** any configured public HTTPS hostname or required representative asset cannot serve the deployed portfolio correctly
- **THEN** the release is not treated as publicly verified and the documented routing or time-limited DNS rollback remains available
