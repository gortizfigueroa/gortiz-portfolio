# Design

## Context

See `proposal.md` for motivation. The current portfolio `main` workflow builds and publishes an image, then uses OpenStack, Barbican, and Infomaniak credentials to deploy from the application checkout. Normal releases apply only the portfolio namespace, Service, Deployment, and four route manifests; shared Cilium, cert-manager, and Gateway resources are reconciled by separate runbooks.

The live shared Gateway is `networking/public-web`, with generated LoadBalancer Service `networking/cilium-gateway-public-web` at `195.15.193.131`. Extraction must preserve those resources and their address. Shared manifests also use the existing `portfolio-gateway` server-side field manager, while application resources use ordinary `kubectl apply`.

The new repository is referred to here as `cluster-platform`; its final GitHub name and private visibility are administrative choices that do not change this design. It will be a separate repository, not a subdirectory of the portfolio repository.

## Goals / Non-Goals

**Goals:**

- Preserve the current push-based deployment behavior while moving its credentials, manifests, scripts, and execution into the platform control plane.
- Make platform configuration the only source used by release automation.
- Keep the application release credential unable to modify platform contents or access cloud/Kubernetes APIs.
- Separate ordinary application releases from shared infrastructure reconciliation.
- Make cutover and rollback explicit, with no period of two active deployment writers.

**Non-Goals:**

- Introducing Flux, image polling, or automatic Git digest updates.
- Building a reusable Helm chart, Kustomize base, or general deployment-contract language.
- Changing Kubernetes resource names, namespaces, replicas, images, probes, routes, certificates, DNS, or resource limits except to resolve proven extraction differences.
- Changing field-manager ownership or moving application runtime secrets to a new secret system.
- Automating GitHub repository creation or changing the independent Azure Static Web Apps workflow.

## Decisions

### 1. Use explicit platform and application directories

Use this initial layout, copying current files rather than designing a new abstraction:

```text
cluster-platform/
  clusters/pck-cputeag/
    bootstrap/                 # Cilium patches and companions
    infrastructure/
      cert-manager/
    networking/
      namespaces.yaml
      gateway.yaml
    apps/portfolio/
      namespace.yaml
      deployment.yaml
      service.yaml
      portfolio-httproute.yaml
      portfolio-http-redirect.yaml
      portfolio-es-httproute.yaml
      portfolio-es-http-redirect.yaml
  registry/applications.yaml
  scripts/
  docs/
  .github/workflows/
```

The portfolio namespace definition will carry the effective `gateway.networking/access: public-web` label currently supplied by `k8s/networking/namespaces.yaml`; the shared namespaces file will retain `networking` and `cert-manager`. This removes duplicate ownership of the portfolio namespace without changing its effective live state.

The shared Gateway remains in `networking/` because it owns common listeners and certificates. Portfolio HTTPRoutes remain under `apps/portfolio/`. Ordinary releases never apply the Gateway file.

**Alternatives considered:** A generic web-app template would reduce future boilerplate but would make extraction and equivalence checks harder. Separate application repositories would retain raw manifests but weaken the chosen governance boundary.

### 2. Keep release versions as validated workflow inputs

Platform Git will own all resource definitions and application settings. The immutable image for a particular release will be supplied as a validated release input, as it is today, rather than introducing a Git-write bot during this extraction. The platform workflow and its run history will record the requested digest and source metadata.

The registry entry for `portfolio` will contain:

- Application identifier and owned/shared classification.
- Exact source repository `gortizfigueroa/gortiz-portfolio` and trusted ref `refs/heads/main`.
- Exact image repository `ghcr.io/gortizfigueroa/gortiz-portfolio`.
- Platform configuration path and Kubernetes application identity.
- Public verification hostnames and required application-specific assets.

The release workflow will accept only `application`, `source_repository`, `source_ref`, `source_sha`, and `image`. It will require exact registry matches and an image matching the registered repository plus `@sha256:` followed by 64 lowercase hexadecimal characters. Other input will be rejected. No application repository checkout or downloaded configuration is permitted.

**Alternatives considered:** Committing every digest to platform Git would provide a stronger Git-only audit trail but requires additional write credentials and merge automation. Keeping the existing digest-input model preserves behavior and leaves that improvement for GitOps.

### 3. Trigger a fixed workflow with an Actions-only GitHub App

The portfolio publish job will request the platform's fixed `release-application.yml` workflow through GitHub's workflow-dispatch API, targeting platform `main`. A dedicated GitHub App will be installed only on `cluster-platform` with `Actions: write` and automatic metadata read access. The owned portfolio repository will store the App ID and private key; its workflow will create a short-lived installation token and call only that workflow endpoint.

The App will have no `Contents` permission and no OpenStack, Infomaniak, Barbican, or Kubernetes credentials. Shared repositories will not receive its credentials. The workflow-dispatch mechanism runs the workflow definition from the platform default branch, so the request cannot select an unreviewed workflow revision.

The application workflow will report “release requested,” not “deployed.” The platform workflow will be authoritative for rollout and public verification. Operators can also dispatch the same workflow manually with a previous known-good digest for rollback.

**Alternatives considered:** `repository_dispatch` would require broader `Contents: write` permission. A reusable called workflow would expose the wrong secret/trust model. A long-lived PAT would be simpler but inferior to short-lived App installation tokens. Registry polling remains a later GitOps option.

### 4. Separate application release and infrastructure workflows

`release-application.yml` will be the only automatic cluster writer. It will:

1. Validate release metadata against the registry without accessing deployment secrets.
2. Enter the protected cluster deployment environment and check out only platform `main`.
3. Reuse the existing temporary KaaS runner-IP and Barbican kubeconfig mechanisms.
4. Record the previous running digest, then apply only the selected application's namespace, Service, digest-rendered Deployment, and routes.
5. Use the existing per-application concurrency group, bounded rollout, localhost check, and public HTTPS/asset checks.
6. Clean up the runner allowance and temporary credentials on every exit path, failing visibly if cleanup fails.

A separate manually dispatched `reconcile-infrastructure.yml` will handle reviewed shared-resource changes with an environment approval gate. Application release credentials must not be able to bypass that gate. Secret-free platform pull-request checks will validate YAML and registry consistency; protected server-side dry-runs will precede shared reconciliation.

**Alternatives considered:** Applying the whole platform repository on every release would be simpler but would violate blast-radius and approval requirements. Leaving infrastructure runbooks in the portfolio would preserve an unwanted second control plane.

### 5. Preserve resource identity and field ownership during extraction

Extraction will copy effective resource definitions and retain existing names, namespaces, labels, annotations, and field managers. In particular, the existing `portfolio-gateway` field-manager name will remain unchanged even though its repository home changes; renaming ownership would require a separate reviewed migration and possible `--force-conflicts` handling.

No resource deletion, namespace recreation, Gateway recreation, generated LoadBalancer deletion, certificate reissuance, or DNS edit is part of the extraction. A no-op release will use the currently running image digest and compare server-side diffs before apply.

**Alternatives considered:** Cleaning up legacy names while moving files is attractive but combines unrelated ownership changes with the highest-risk part of the cutover.

### 6. Move credentials before removing the legacy writer

The same restricted OpenStack application credential and Infomaniak token will be configured in the platform deployment environment, and platform-only retrieval will be tested without exposing values. The portfolio repository's cluster secrets will remain unused during initial platform validation, then be removed after central deployment succeeds.

The old application deploy job will be disabled before the first live platform apply. The new application release-request job will be enabled only after the platform has completed a no-op release as the sole writer. Finally, portfolio `k8s/`, cluster scripts, and cluster runbooks will be removed, leaving only image publishing and release-request documentation.

## Risks / Trade-offs

- [Two writers produce conflicting state] → Pause application releases, disable the legacy deploy job before enabling the platform writer, and treat any enabled legacy path as a cutover blocker.
- [A copied manifest changes live shared infrastructure] → Record resource identity and health baselines, use server-side diffs, preserve field managers, and exclude shared resources from application releases.
- [The shared public IP is released] → Never delete the Gateway or generated LoadBalancer Service; explicitly verify their UIDs/address before and after cutover.
- [The release App is misused] → Limit it to `Actions: write` on one repository, protect platform `main`, validate all inputs, keep application code out of the workflow, and require environment approval for infrastructure or shared-app operations.
- [Release metadata is forged by someone holding the App credential] → Treat that credential as release authority only for the owned portfolio, store it only in trusted-push workflows, and do not issue release credentials to shared repositories. The registry constrains the blast radius to the registered image and application.
- [Dispatch succeeds but deployment later fails] → Make platform Actions the deployment status of record, document that distinction in the portfolio, and retain bounded verification and manual digest rollback.
- [Credential migration creates an outage or exposure] → Test platform retrieval independently, never print secrets, remove old repository secrets only after central success, and preserve the existing Barbican rotation runbook.
- [Digest input is less auditable than a Git commit] → Record all release metadata in platform workflow logs and the deployment runbook; adopt digest-in-Git automation with the later GitOps change.

## Migration Plan

1. **Baseline:** Record the running portfolio digest, Deployment and route state, Gateway/LoadBalancer UIDs and address, Certificate readiness, and all four public HTTPS/asset checks. Do not export certificate or credential payloads.
2. **Build the platform control plane:** Create the protected platform repository, copy effective configuration and operational tooling, add the registry and workflows, configure protected environments and secrets, and run secret-free validation. The legacy portfolio writer remains the only active writer.
3. **Validate without changing releases:** Exercise invalid repository/ref/image/digest requests and confirm they cannot reach deployment credentials or cluster apply. Review server-side diffs for the portfolio resources and confirm no shared-resource apply is included.
4. **Cut over:** Pause portfolio releases and disable its legacy deploy job. Manually dispatch the platform workflow with the currently running digest; verify a no-op application release, unchanged Gateway/LoadBalancer identity and address, private/public health, and complete credential cleanup.
5. **Enable the application contract:** Merge the portfolio workflow that publishes and requests a platform release, removes direct deployment configuration/tooling, and points operators to platform runbooks. Verify the first automatic digest release end to end.
6. **Remove legacy access:** Remove portfolio OpenStack/Infomaniak cluster secrets and variables after success. Audit both repositories and confirm only the platform deployment environment can retrieve cluster credentials.
7. **Verify rollback:** Dispatch a platform release with the previous known-good digest, verify rollout and all public checks, then restore the desired digest. Do not test rollback by deleting shared networking resources.

If validation fails before step 4, the legacy path remains the only writer and can continue unchanged. If cutover fails after the legacy writer is disabled, stop releases and use the platform or local administrator runbook to restore the previous digest; do not re-enable both writers. Repository cleanup can be reverted only after the platform writer is disabled and a single replacement writer is explicitly selected.
