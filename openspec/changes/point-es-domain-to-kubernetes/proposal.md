# Proposal

## Why

The shared Cilium Gateway now serves the portfolio over HTTPS for the `.com` validation hostnames, while the primary `guillermoortiz.es` domain still points to Azure Static Web Apps. The owner is ready to move the production `.es` website onto the KaaS cluster, reusing the proven Gateway, cert-manager, DNS, verification, and rollback pattern from the previous change.

## What Changes

- Record a production-readiness go/no-go decision before cutover, including single-worker availability and capacity risk, recovery expectations, explicit owner acceptance of a 15-minute health-attempt budget plus the DNS-TTL-dependent recovery tail, and the limited duration of the Azure fallback.
- Extend the shared Cilium Gateway with HTTPS listeners for `guillermoortiz.es` and `www.guillermoortiz.es`, using a dedicated production TLS Secret (`guillermoortiz-es-tls`) and keeping the existing `.com` listeners unchanged.
- Validate `.es` certificate issuance with the existing `letsencrypt-staging` ClusterIssuer first, then issue a production SAN certificate with `letsencrypt-production`. On success, retire the staging Certificate/Secret only after production issuance and trusted HTTPS verification; on abort, initiate in-flight `.es` Certificate reconciliation shutdown immediately, restore DNS without waiting for diagnostics or descendant cleanup, then collect remaining non-secret diagnostics and verify both Certificates remain absent so cert-manager cannot continue or resume retrying.
- Add `.es` portfolio HTTPRoutes for HTTPS traffic and same-host HTTP-to-HTTPS redirects, mirroring the `.com` routes and keeping the portfolio Service as `ClusterIP` behind the existing shared load balancer.
- Cut over only the `.es` apex `A` record and `www` `CNAME` in Infomaniak DNS to the shared Gateway IP (`195.15.193.131`), preserving MX, SPF, DKIM, verification TXT, `autoconfig`, and `autodiscover`. Use a 15-minute health budget and restore the fresh pre-cutover records immediately on a blocking failure or timeout, unless the owner explicitly directs continued cluster diagnosis instead of rollback; record the actual elapsed recovery time and any approved exception.
- Keep the Azure Static Web Apps resource and its previous DNS destinations available for immediate rollback while its custom-domain bindings and certificates remain valid. Record their validity during preflight and do not promise indefinite DNS-only rollback because Azure managed-certificate renewal requires the domain to resolve to Azure.
- Prepare the cutover and rollback runbook before changing DNS, but activate mandatory `.es` CI checks only after `.es` is healthy. Update routine deployment verification to check portfolio HTML and representative assets through all four `.com` and `.es` HTTPS hostnames.
- Use a TTL-safe maintenance-window rollback exercise before final acceptance, or reuse evidence from an actual TTL-safe abort that already proved Azure recovery, then verify the final cluster state and rerun the complete acceptance suite without an additional owner-declined DNS flip. Final documentation must describe Azure as a limited rollback destination, not the active provider.
- Keep the `.com` routes and certificate working during and after the cutover.

## Capabilities

### New Capabilities

- None.

### Modified Capabilities

- `public-web-routing`: Adds production `.es` routing, bounded cutover failure handling, TLS, DNS preservation, and time-limited Azure rollback; removes stale assumptions that `.es` must retain its previous provider.
- `kubernetes-deployment`: Extends post-deploy public verification to include portfolio HTML and representative assets through both `.es` HTTPS hostnames alongside the existing port-forward and `.com` checks.

## Impact

- **Kubernetes:** `k8s/networking/gateway.yaml` gains two `.es` HTTPS listeners and a new TLS Secret reference; new `.es` HTTPRoute and HTTP redirect manifests are added in the `portfolio` namespace. The shared Gateway, LoadBalancer Service, Cilium configuration, cert-manager installation, and portfolio Deployment/Service remain otherwise unchanged.
- **TLS:** A new `networking/guillermoortiz-es-tls` production certificate covers both `.es` hostnames. On success, the temporary staging Certificate/Secret is removed after trusted production HTTPS succeeds. On abort, in-flight `.es` Certificate shutdown is initiated immediately and remaining diagnostics are collected only after DNS restoration is underway, while TLS Secrets remain secured in Kubernetes.
- **DNS:** Infomaniak DNS for `guillermoortiz.es` changes only the apex `A` record and `www` `CNAME`. The observed pre-cutover values are `20.101.2.157` and `green-stone-00367b903.3.azurestaticapps.net.`, but a fresh authoritative export is the rollback source of truth. Mail, authentication, and verification records are preserved.
- **Availability:** Clients that resolve `.es` to the cluster can lose both ordinary HTTP and HTTPS website access between DNS cutover and production routing/certificate readiness. The health attempt aborts after at most 15 minutes or immediately on a blocking failure unless the owner explicitly directs continued diagnosis instead. Client recovery after DNS restoration also requires the applicable cached cluster-response TTL to expire: up to 300 seconds after successful TTL reduction or 3600 seconds otherwise. Actual elapsed time is recorded for every path.
- **CI and documentation:** `.github/workflows/deploy.yml`, `docs/public-gateway.md`, `docs/deployment.md`, and `README.md` are updated in safe phases to document the cutover and verify all four hostnames without enabling failing `.es` checks before cutover.
- **Rollback:** Restoring the fresh pre-cutover `.es` web records returns the site to Azure only while its custom-domain bindings and certificates remain valid. The Azure resource is not deleted by this change.
