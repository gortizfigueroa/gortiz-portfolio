# Tasks

## 1. Baseline and external platform setup

- [x] 1.1 Record the current portfolio image digest, application and route state, Gateway and generated LoadBalancer UIDs/address, Certificate readiness, and all four HTTPS/asset checks in private evidence outside both repositories; verify the baseline is healthy and contains no credential or certificate private-key payloads.
- [x] 1.2 Manually create the separate `cluster-platform` GitHub repository and local checkout, protect its default branch and deployment environments, and document its actual URL/path; verify it is not a subdirectory of the portfolio and that no existing portfolio deployment setting has changed.

## 2. Extract configuration and operational documentation

- [x] 2.1 Create the platform cluster layout and copy the current Cilium bootstrap, cert-manager, and shared networking configuration without renaming resources or field managers; verify YAML parses and the files preserve the effective shared-resource definitions.
- [x] 2.2 Copy the portfolio namespace, Deployment, Service, and four route manifests into `clusters/pck-cputeag/apps/portfolio/`, consolidating the existing public-web namespace label into the application namespace; verify a source/target comparison shows no effective change beyond removing duplicate namespace ownership.
- [x] 2.3 Copy `fetch-kubeconfig.sh`, `install-kubeconfig.sh`, `store-kubeconfig.sh`, `kaas-ip-filter.py`, and the deployment, public-gateway, and rotation runbooks into the platform repository, updating paths and repository references; verify documented commands resolve to existing platform files and the credential-exposure and rotation guidance remains present.
- [x] 2.4 Add platform ignore rules for OpenStack and Kubernetes credential files and audit the copied content; verify no kubeconfig, OpenStack credential payload, certificate private key, or generated Python cache is tracked.

## 3. Implement the platform release control plane

- [x] 3.1 Add `registry/applications.yaml` with the owned portfolio binding, configuration path, hostnames, and assets, plus a validator that rejects wrong repositories, refs, image repositories, mutable tags, malformed digests, and unregistered applications; verify valid and invalid cases pass focused automated tests.
- [x] 3.2 Add `release-application.yml` and any supporting platform scripts by adapting the existing deployment logic to registry-selected application paths and validated digest input; verify workflow/shell syntax, per-application concurrency, bounded rollout, previous-digest logging, private/public checks, and cleanup behavior are present, and confirm the workflow references no shared infrastructure apply path or application checkout.
- [x] 3.3 Add a manually dispatched, environment-approved `reconcile-infrastructure.yml` and secret-free pull-request validation for registry tests, YAML, workflows, and shell scripts; verify infrastructure dispatch requires approval and application release validation cannot access deployment-environment secrets.
- [x] 3.4 Configure the platform deployment environment with the existing restricted OpenStack and Infomaniak values without printing them, then test Barbican retrieval, Kubernetes connectivity, and temporary-file cleanup from the platform tooling; verify the old portfolio secrets remain otherwise unused and no retrieved payload appears in logs or repository files.
- [x] 3.5 Create and install a dedicated GitHub App only on the platform repository with `Actions: write`, metadata read, and no `Contents` permission; verify an installation token can dispatch the fixed release workflow but cannot read private repository contents or access OpenStack, Barbican, Infomaniak, or Kubernetes APIs.

## 4. Validate and perform single-writer cutover

- [x] 4.1 Run platform pull-request checks and submit invalid release requests for repository, ref, image, and digest mismatches; verify every request fails before deployment credentials are exposed and the live portfolio digest and routing remain unchanged.
- [x] 4.2 Execute a protected server-side dry-run using the currently running portfolio digest; verify the diff contains no unintended application changes and no Cilium, cert-manager, Gateway, certificate, or DNS reconciliation, with temporary runner access removed afterward.
- [x] 4.3 Pause portfolio releases, wait for in-flight deployments, and disable the legacy portfolio deploy job before enabling live platform apply; verify repository/workflow settings demonstrate that the platform is the only active writer.
- [x] 4.4 Manually dispatch the platform release with the currently running digest; verify successful rollout, localhost and all public HTTPS/asset checks, unchanged Gateway/LoadBalancer UIDs and address, unchanged certificates/DNS, and successful runner-IP and credential cleanup.

## 5. Convert the portfolio to image publication plus release request

- [x] 5.1 Add the release GitHub App ID and private key to the owned portfolio repository's trusted-push configuration; verify pull-request and fork jobs cannot access them and the portfolio still has no need for cluster credentials.
- [x] 5.2 Replace the portfolio deploy job with a trusted-`main` release-request job that calls only the platform `release-application.yml` workflow using the published digest and source metadata; verify workflow syntax and confirm pull requests still run checks without publishing or requesting a release.
- [x] 5.3 Remove the portfolio `k8s/` tree, migrated cluster scripts, and migrated cluster runbooks after confirming their platform copies, and update `README.md` to distinguish image publication/release-request success from platform deployment status; verify repository searches show no direct deploy path or kubeconfig tooling and the application lint, typecheck, build, and container checks still pass.
- [x] 5.4 Merge the portfolio conversion and observe its first automatic platform release; verify the application reports only “release requested,” the platform deploys the exact published digest, and rollout plus every private/public verification succeeds.
- [x] 5.5 Remove the legacy OpenStack and Infomaniak cluster secrets and variables from the portfolio repository; verify a GitHub settings/workflow audit finds only the narrowly scoped release integration for cluster deployment and confirms the independent Azure workflow is unchanged.

## 6. Rollback and final integration verification

- [x] 6.1 Use the platform workflow to deploy the previous known-good digest and then restore the desired digest; verify both rollouts and all health checks succeed while shared Gateway/LoadBalancer identity, certificates, routes, and DNS remain stable.
- [x] 6.2 Perform the final two-repository audit and verify all platform registry/governance scenarios, a single active portfolio writer, no application cluster credentials or manifests, no repository secret material, accurate platform runbooks, and one shared public entry point serving all four portfolio hostnames.
