# Tasks

## 1. Managed-networking preflight

- [x] 1.1 Create `docs/public-gateway.md` and a repository-owned ConfigMap patch containing only the minimal required Gateway/Envoy fields; record observed versions, LoadBalancer cost/IP and managed-drift warnings, save an effective Cilium backup outside the repository, and verify with server-side dry-run that the patch adds only those fields without an upstream Helm upgrade.
- [x] 1.2 Install the required Standard Gateway API `v1.6.3` CRDs and verify `gatewayclasses`, `gateways`, `httproutes`, and `referencegrants` appear in `kubectl api-resources` before installing cert-manager.

## 2. Gateway and certificate controllers

- [x] 2.1 Apply the repository-owned Cilium ConfigMap patch with a dedicated server-side field manager, perform controlled operator/agent restarts, and verify the setting remains present afterward, healthy Cilium/Envoy workloads, a ready `cilium` GatewayClass, no relevant controller errors, and an unchanged portfolio ClusterIP Service.
- [x] 2.2 Install a pinned supported cert-manager release and CRDs with `config.gatewayAPI.enabled=true`; verify its controller, webhook, and CA injector are Ready and Gateway API integration initializes without errors.
- [x] 2.3 Add staging and production ClusterIssuers using the `gatewayHTTPRoute` HTTP-01 solver, document them in `docs/public-gateway.md`, and verify both issuers report ready.

## 3. Shared routing and web DNS

- [x] 3.1 Add the `networking` namespace and shared HTTP Gateway with explicit route-namespace permissions; verify `Accepted=True`, `Programmed=True`, exactly one external IPv4 address, and no NodePort or application-owned LoadBalancer Service.
- [x] 3.2 Add the portfolio HTTPRoute for both `.com` hostnames and verify its parent conditions are `Accepted` and `ResolvedRefs`, direct-IP Host-header requests reach the portfolio, an unknown Host is rejected, and the Service remains ClusterIP.
- [x] 3.3 Document and perform the minimal DNS change—apex A to the Gateway IP and `www` CNAME to `guillermo-ortiz.com.`—then verify both records on `ns11` and `ns12`, exact MX/SPF/DKIM/autoconfig/autodiscover parity with the export, and HTTP 200 from the unchanged `.es` site.

## 4. Staged TLS and public HTTPS

- [x] 4.1 Add the two HTTPS listeners with staging issuer annotations and a separate staging Secret; verify solver HTTPRoutes attach, ACME staging issues one Certificate containing both hostnames, and listener `ResolvedRefs` becomes true.
- [x] 4.2 Switch the listeners to the production issuer/Secret and add same-host HTTP-to-HTTPS redirects; verify the production Certificate is Ready with both SANs, both HTTPS URLs return the portfolio with trusted certificates, both HTTP URLs redirect to HTTPS, and assets/CV remain reachable.
- [x] 4.3 Remove only the temporary staging Certificate/Secret and audit repository files and deployment output for certificate or ACME private keys; verify no private-key material is present and the production TLS Secret remains in `networking`.

## 5. Routine deployment, documentation, and rollback

- [x] 5.1 Update `.github/workflows/deploy.yml` so trusted deployments can reconcile the portfolio-specific HTTPRoute and run public `.com` HTTPS checks without reinstalling shared infrastructure; retain the port-forward check and verify workflow syntax plus a trusted deployment executing both verification paths.
- [x] 5.2 Update `README.md`, `docs/deployment.md`, and `docs/public-gateway.md` with the new public endpoint, bootstrap/operational procedures, Cilium drift detection/reapplication, shared-IP preservation, troubleshooting, and rollback; verify the documented commands work and no text still claims the deployment is localhost-only.
- [x] 5.3 Run the complete acceptance suite and record the results: both HTTPS hostnames serve the portfolio, unknown hosts are rejected, HTTP redirects preserve hostname, one shared LoadBalancer and no NodePort exist, mail DNS matches its export, and the `.es` website remains healthy.
- [x] 5.4 Exercise the documented `.com` routing rollback by temporarily removing and restoring only the test HTTPRoute; verify web behavior is withdrawn/restored, the load-balancer IP does not change, and mail DNS and `.es` remain unaffected.

## Workflow follow-up

- When archiving, update the main `kubernetes-deployment` Purpose so it describes a ClusterIP backend behind controlled shared public routing rather than port-forward-only access.
