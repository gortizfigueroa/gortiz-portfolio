# Design

## Context

See `proposal.md` for motivation and `specs/` for the behavior contract.

Read-only inspection shows Kubernetes `v1.37.2`, Cilium `v1.20.5`, a running standalone Cilium Envoy DaemonSet, `kube-proxy-replacement=true`, and `enable-l7-proxy=true`. The OpenStack cloud controller supports Infomaniak LoadBalancer Services. There are currently no Gateway API CRDs, GatewayClasses, IngressClasses, public Services, or cert-manager workloads.

Cilium is KaaS-managed: its ConfigMap contains Helm/Flux ownership metadata, but the cluster exposes no HelmRelease API and the public KaaS API exposes no Cilium settings. The owner has explicitly accepted a narrow IaC-owned ConfigMap patch and its possible drift during provider reconciliation or upgrades; upstream Helm upgrades remain prohibited. Cilium 1.20 documentation calls for Gateway API `v1.6.3` CRDs, which must be preferred over a newer unverified API bundle.

The portfolio already has a healthy single-replica Deployment and ClusterIP Service. The `.com` zone has working Infomaniak mail records but no web records. The live `.es` website remains on Azure Static Web Apps.

## Goals / Non-Goals

**Goals:**
- Establish one reusable shared public entry point with declarative routing and automated HTTPS.
- Serve both `.com` test hostnames from the existing portfolio Service.
- Separate infrastructure bootstrap from routine application deployment.
- Preserve mail DNS, certificate private-key confidentiality, and a tested rollback path.

**Non-Goals:**
- No `.es` hosting or DNS cutover, registrar change, mail migration, or additional application deployment.
- No high-availability redesign of the single-worker cluster.
- No wildcard certificate, DNS-01 webhook, ListenerSet, cross-namespace backend, or per-application load balancer.
- No automatic switch to another ingress implementation if Cilium Gateway API cannot be enabled safely.

## Decisions

1. **Use Cilium Gateway API with the Standard `v1.6.3` CRDs.** This matches the installed Cilium 1.20 support documentation and provides a durable shared-routing model. Cilium Ingress is simpler but rejected for this greenfield deployment because the user selected the Gateway API direction; Envoy Gateway adds an unnecessary second control plane. If the accepted ConfigMap patch cannot enable Gateway support safely, pause and report rather than replacing the architecture silently.

2. **Manage the Cilium Gateway setting as a narrow declarative ConfigMap patch.** The owner explicitly chose direct cluster configuration over a provider-supported path. Back up the effective ConfigMap, then server-side apply only the minimal required Gateway/Envoy fields (`enable-gateway-api`, `enable-envoy-config`, `bpf-lb-algorithm-annotation`, and `bpf-lb-sock-hostns-only`) with a dedicated field manager and perform controlled Cilium operator/agent restarts. Do not run an upstream Helm upgrade. Preserve kube-proxy replacement and the L7 proxy, detect future drift, and reapply the repository patch if KaaS overwrites it. Because direct activation does not render Helm-managed companions, also declare additive operator RBAC, the `cilium` GatewayClass, and the version-matched `CiliumEnvoyConfig` CRD rather than patching the managed ClusterRole.

3. **Create one shared Gateway in a `networking` namespace.** Its Cilium-generated LoadBalancer Service is the only public web load balancer and its external IPv4 address is the DNS target. Preserve that Service and Gateway during ordinary application rollbacks because recreating them can change the billable load balancer/IP. No NodePort or host-network exposure is used.

4. **Separate shared infrastructure from application routes.** The Gateway and TLS Secret live in `networking`; the portfolio HTTPRoute lives beside its Service in `portfolio`. Listener route selectors explicitly admit the application and ACME-solver namespaces. No ReferenceGrant is required because each HTTPRoute uses a backend in its own namespace and each TLS Secret is in the Gateway namespace. Future applications reuse the same Gateway rather than creating their own.

5. **Use cert-manager with Gateway support and ACME HTTP-01.** Install a pinned, supported cert-manager release and CRDs with `config.gatewayAPI.enabled=true`, after the Gateway CRDs exist. Configure staging and production ClusterIssuers using the `gatewayHTTPRoute` solver. This avoids a DNS-provider credential and works because the test domain has no existing website. Infomaniak DNS-01 remains unnecessary.

6. **Issue one SAN certificate for the two `.com` hostnames.** Use separate HTTPS listeners for the apex and `www`, both terminating TLS and referencing the same Secret so cert-manager aggregates the names into one Certificate. Validate the complete HTTP-01 flow against the ACME staging issuer first, using a separate staging Secret. Then switch to the production issuer and production Secret, verify browser trust, and remove only the temporary staging Certificate/Secret.

7. **Keep port 80 available for challenges and HTTPS redirection.** The HTTP listener accepts the solver routes, while normal web routes redirect to HTTPS on the same hostname. The more specific ACME challenge routes must remain functional alongside the catch-all HTTPS redirect for that hostname.

8. **Route both hostnames directly to the portfolio.** One HTTPRoute in `portfolio` contains both hostnames and forwards `/` to the existing `portfolio` Service on port 80. Both names serve the application; a canonical apex-versus-`www` redirect is not part of this test. Unconfigured hosts receive no portfolio route.

9. **Make the smallest possible DNS change.** After the Gateway has a stable external IP, export the `.com` zone and add an apex A record for that IP plus a `www` CNAME to `guillermo-ortiz.com.`. Do not add AAAA without a confirmed IPv6 endpoint. MX, SPF, DKIM, autoconfig, and autodiscover remain byte-for-byte equivalent, and no `.es` record is edited.

10. **Bootstrap shared infrastructure separately from application CI.** A documented, reviewed bootstrap installs CRDs/controllers and shared Gateway/Issuer resources. Routine application CI continues to deploy the digest-based image and may manage the portfolio-specific HTTPRoute, then performs its existing port-forward check and public `.com` HTTPS checks. Shared infrastructure is not reinstalled on every deployment, and no Infomaniak DNS API token is added to CI.

11. **Use observable status and external behavior as verification.** Check Gateway `Accepted`/`Programmed`, listener `ResolvedRefs`, HTTPRoute parent status, Certificate `Ready`, LoadBalancer IP, and certificate SANs. Then test both hostnames, HTTP-to-HTTPS redirects, unknown-host rejection, application assets/CV, mail DNS parity, and the unchanged `.es` site. DNS verification must not depend on installing `dig`.

12. **Keep specification documentation coherent at completion.** The delta replaces private-only deployment behavior. When the change is archived, also update the main `kubernetes-deployment` Purpose so it no longer describes the application as reachable only through port-forward.

## Risks / Trade-offs

- [KaaS reconciliation or upgrades overwrite the Cilium field] → Back up the effective ConfigMap, use a narrow repository-owned patch, detect and reapply drift, and evaluate the provider-supported option if this becomes a maintenance burden.
- [Gateway CRD/controller version mismatch] → Install only the Cilium-documented `v1.6.3` Standard CRDs and check controller logs and resource conditions.
- [cert-manager Gateway support is beta] → Exercise staging first and inspect generated Certificates and solver HTTPRoutes; do not involve the live `.es` domain.
- [HTTP-01 solver cannot attach or port 80 is unreachable] → Verify namespace route permissions, listener status, public firewall/LB health, and direct external challenge reachability before production issuance.
- [Single worker remains an availability bottleneck] → Treat `.com` as a routing validation, not proof of high availability; assess resilience before the later `.es` cutover.
- [Deleting the generated LoadBalancer Service releases or changes the public IP] → Retain shared infrastructure during app rollback and document explicit IP-release as a separate destructive action.
- [A shared Gateway increases blast radius] → Restrict route namespaces, review shared-manifest changes separately, and avoid catch-all application routes.
- [Web DNS edits accidentally alter mail] → Export before editing and compare MX, SPF, DKIM, autoconfig, and autodiscover afterward on both Infomaniak authoritative servers.
- [Certificate or ACME account keys leak] → Keep them only in Kubernetes Secrets and scan repository/deployment output for private-key material.
- [Public HTTPS checks make routine CI dependent on the test domain] → Retain the port-forward check and report public verification separately so failures are diagnosable.

## Migration Plan

1. Back up the effective Cilium configuration and `.com` zone; create and server-side dry-run the narrow Cilium patch, document the accepted managed-drift risk, and verify public load-balancer prerequisites.
2. Install the pinned Gateway CRDs, enable Cilium Gateway support, and install cert-manager with Gateway integration. Confirm controllers become healthy without changing the portfolio Service.
3. Create the shared HTTP Gateway and obtain its external IP. Add the portfolio HTTPRoute and test direct HTTP requests to the IP with each expected Host header before changing DNS.
4. Add the `.com` apex and `www` web records, verify them on both Infomaniak authoritative servers, and confirm all mail records remain unchanged.
5. Configure HTTP-01 with the staging issuer, validate solver routing and certificate issuance, then switch to the production issuer/Secret and enable normal HTTP-to-HTTPS redirection.
6. Run the complete acceptance suite, update routine deployment verification and rollback documentation, and monitor the test deployment. Leave `.es` on Azure throughout.

### Rollback

- For application or routing failure, remove the `.com` HTTPRoute or its two web DNS records; the domain had no previous website, so no prior A/CNAME destination needs restoration.
- Keep the shared Gateway/LoadBalancer for diagnosis unless its removal is specifically required; deleting it may relinquish the IP.
- For certificate failure, restore the last known-good listener/Secret configuration and retain port-forward application verification.
- For Cilium/controller failure, remove dependent Gateway resources before restoring the saved ConfigMap and repeating the controlled restarts. Do not delete shared CRDs while resources still reference them.
- Mail records and the `.es` website require no rollback because this change never modifies them.
