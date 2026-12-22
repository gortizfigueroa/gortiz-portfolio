# Proposal

## Why

The portfolio repository currently owns both the application and the control plane for the shared `pck-cputeag` cluster, including Cilium bootstrap, cert-manager, public routing, and cluster-admin credential workflows. Extracting these responsibilities now establishes a governed platform that can deploy additional owned and shared projects without distributing cluster credentials or coupling their repositories to cluster operations.

## What Changes

- Create a separate platform repository as the single source of truth for shared cluster infrastructure and per-application Kubernetes configuration.
- Move the existing Cilium, cert-manager, Gateway, portfolio deployment, Service, routes, operational scripts, and cluster runbooks into that repository without intentionally recreating live resources or changing the shared public IP.
- Introduce a central application registry and protected deployment path so only the platform control plane reconciles cluster resources and holds cloud or Kubernetes deployment credentials.
- Change portfolio CI to test, build, publish an immutable GHCR image, and request a platform release; the platform validates the trusted release request and deploys the supplied digest using the centrally owned configuration.
- Make the platform repository the only deployment writer before removing the portfolio repository's direct deployment path, then verify rollout, public HTTPS behavior, rollback, and credential cleanup.
- Preserve automatic releases for the owned portfolio repository; require explicit platform review for shared-application onboarding and for infrastructure, hostname, certificate, or DNS changes.
- **BREAKING:** Direct deployment from the portfolio checkout and its cluster/cloud deployment credentials will be removed. Application releases will use the platform release contract instead of applying `k8s/` manifests from the application repository.

This extraction will not introduce Flux, a general application templating framework, automatic DNS management, a runtime-secret redesign, or a second application. Those are follow-up concerns after the ownership boundary is proven.

## Capabilities

### New Capabilities

- `platform-configuration-governance`: Central ownership of cluster and application desired state, trusted application onboarding, single-writer reconciliation, and approval boundaries for owned versus shared projects.

### Modified Capabilities

- `kubernetes-deployment`: Portfolio CI stops at immutable image publication and a trusted release request; centrally owned platform configuration performs deployment, verification, concurrency control, and rollback.
- `public-web-routing`: Shared ingress infrastructure and portfolio-specific routes become platform-managed while preserving existing hostnames, certificates, private backends, DNS safety, and the single public entry point.
- `secret-management`: Cluster and cloud deployment credentials move exclusively to the platform control plane; application repositories retain no deployment credentials or kubeconfig tooling.

## Impact

- A new external platform repository and its protected GitHub Actions workflows, deployment environments, application registry, and operational documentation.
- Current `.github/workflows/deploy.yml`, `k8s/`, `scripts/fetch-kubeconfig.sh`, `scripts/install-kubeconfig.sh`, `scripts/store-kubeconfig.sh`, `scripts/kaas-ip-filter.py`, and cluster-operation sections under `docs/` and `README.md`.
- GitHub repository secrets/variables, a narrowly scoped release-request integration between the portfolio and platform repositories, Infomaniak Barbican/KaaS access, and the live `pck-cputeag` cluster.
- The existing `Dockerfile`, application source, image contents, GHCR package, public hostnames, backend Service type, and user-facing portfolio behavior remain unchanged.
