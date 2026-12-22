# Design

## Context

See `proposal.md` for motivation and `specs/` for the behavior contract.

Read-only inspection of the live environment on 2026-12-22 confirms:

- The shared Cilium Gateway `networking/public-web` is `Accepted=True` and `Programmed=True`, has the single address `195.15.193.131`, and backs it with the `LoadBalancer` Service `networking/cilium-gateway-public-web`.
- The Gateway carries `cert-manager.io/cluster-issuer: letsencrypt-production` and has three listeners: `http`, `https-com-apex`, and `https-com-www`. Both HTTPS listeners reference the production Secret `guillermo-ortiz-com-tls`.
- cert-manager generated the Gateway-owned `Certificate` `networking/guillermo-ortiz-com-tls` with `issuerRef` `letsencrypt-production`, both `.com` DNS names, and annotations:
  - `acme.cert-manager.io/http01-parentrefkind: Gateway`
  - `acme.cert-manager.io/http01-parentrefname: public-web`
- cert-manager v1.22.0 supports these parent-ref annotations on a standalone Certificate; they direct its ACME solver HTTPRoute to the named Gateway.
- The portfolio has `HTTPRoute` resources `portfolio/portfolio-com` and `portfolio/portfolio-com-http-redirect`; the portfolio Service remains `ClusterIP` and its single-replica Deployment is available. The cluster still has a single worker, so the previous change's requirement to assess resilience before the `.es` cutover remains applicable.
- Live public DNS for `guillermoortiz.es` is served by `ns11.infomaniak.ch` and `ns12.infomaniak.ch`:
  - apex `A 20.101.2.157`
  - `www` `CNAME green-stone-00367b903.3.azurestaticapps.net.`
  - `MX 5 mta-gw.infomaniak.ch.`
  - `TXT _bf3wivu9esaeu64f2xotol9ftyncgbu` (domain-verification record)
  - `TXT v=spf1 include:spf.infomaniak.ch -all`
  - `20251216._domainkey` DKIM `TXT`
  - `autoconfig` and `autodiscover` `CNAME infomaniak.com.`
  - no `AAAA` or `CAA` record
- The Azure URLs currently return HTTP 200 with valid TLS. The certificates presented during inspection expire on 2027-06-06 for the apex and 2027-05-03 for `www`; preflight must refresh these observations and inspect the actual custom-domain bindings.
- Microsoft documents that Azure Static Web Apps managed-certificate renewal requires the custom domain to resolve to the app. Preserving the Azure resource and verification TXT therefore supports an immediate fallback but does not guarantee indefinite DNS-only rollback after DNS moves away.
- The untracked `guillermoortiz.es.zone.txt` is an earlier Azure DNS export (it shows an Azure `ALIAS` at the apex). The live Infomaniak zone has an apex `A` record, so implementation must take fresh exports from Infomaniak and treat them as the pre-cutover authority.
- `docs/public-gateway.md`, `docs/deployment.md`, and `README.md` currently state that `.es` remains on Azure Static Web Apps.

## Goals / Non-Goals

**Goals:**
- Serve both `.es` hostnames through the existing shared Gateway/LoadBalancer without changing the public IP or introducing a second Gateway.
- Reuse the proven cert-manager HTTP-01 Gateway solver and the existing production/staging ClusterIssuers.
- Keep `.com` production TLS and routes unchanged throughout the cutover.
- Make an explicit production-readiness decision, bound the health attempt before abort, and account for the DNS-cache recovery tail and validity of the Azure fallback.
- Preserve every non-web `.es` DNS record and test a fresh-export-driven, TTL-safe rollback before final acceptance.

**Non-Goals:**
- No high-availability redesign of the single-worker cluster; its availability risk requires explicit owner acceptance instead.
- No DNS-01 solver, Infomaniak DNS API token, or cert-manager webhook.
- No new Gateway, LoadBalancer, persistent NodePort, or host-network exposure.
- No change to the application image, Deployment, or ClusterIP Service.
- No removal of the Azure Static Web App resource or the `.es` verification TXT record.
- No deletion or renaming of the existing `.com` routes or certificate.
- No promise that Azure DNS-only rollback remains valid after its custom-domain bindings or certificates cease to be valid.

## Decisions

1. **Make production readiness a go/no-go prerequisite.**
   Before editing DNS, capture fresh `.es` and `.com` authoritative records/exports, verify the worker is Ready without resource-pressure conditions, confirm portfolio/Gateway/cert-manager health and capacity, and review recovery expectations. Record explicit owner acceptance of the single-worker availability risk, the 15-minute health-attempt budget plus the TTL/operational recovery tail, and the time-limited Azure fallback. A failed health check or absent acceptance stops the change before DNS modification.

2. **Extend the existing Gateway with two `.es` HTTPS listeners.**
   Add `https-es-apex` (`guillermoortiz.es`) and `https-es-www` (`www.guillermoortiz.es`) to `k8s/networking/gateway.yaml`, both terminating TLS with a new Secret `guillermoortiz-es-tls`, using the same `allowedRoutes` namespace selector as the `.com` listeners. Keeping the existing `http`, `https-com-apex`, and `https-com-www` listeners unchanged preserves `.com` routing, certificate ownership, and the shared `195.15.193.131` address. A separate certificate Secret per domain pair keeps `.es` issuance and rollback isolated from the live `.com` certificate.

3. **Keep `.es` routes separate from `.com` routes.**
   Add `k8s/networking/portfolio-es-httproute.yaml` (`HTTPRoute` `portfolio-es`) with parent refs to `https-es-apex` and `https-es-www`, and `k8s/networking/portfolio-es-http-redirect.yaml` (`HTTPRoute` `portfolio-es-http-redirect`) on listener `http` with `RequestRedirect` to HTTPS. This mirrors the `.com` resources and allows either domain's application route to be withdrawn or restored independently. The backend remains `portfolio` Service port 80 with type `ClusterIP`.

4. **Use an isolated staging Certificate and retain it through trusted production verification.**
   Do not switch the Gateway-wide issuer annotation to staging: that could reconcile the existing `.com` Certificate to staging and replace its production Secret. Instead, create a standalone temporary Certificate named `guillermoortiz-es-staging-tls` in `networking` with:
   - `issuerRef` `letsencrypt-staging`
   - `secretName: guillermoortiz-es-staging-tls`
   - `dnsNames: [guillermoortiz.es, www.guillermoortiz.es]`
   - `acme.cert-manager.io/http01-parentrefkind: Gateway`
   - `acme.cert-manager.io/http01-parentrefname: public-web`

   This exercises the `gatewayHTTPRoute` solver on port 80 without changing the Gateway's production annotation. Keep the staging Certificate and Secret in place while applying the production listeners/routes and issuing `guillermoortiz-es-tls`. On the success path, delete only the staging Certificate and Secret after production `Ready=True`, listener/Route health, and trusted HTTPS on both `.es` hostnames have succeeded. On the abort path, decision 5 instead initiates removal of in-flight Certificate resources immediately and collects remaining diagnostics only after DNS restoration is underway. This matches the proposal/spec contract and preserves staging evidence for diagnosis until production is proven.

5. **Bound the health attempt, stop ACME reconciliation on abort, and account for the DNS recovery tail.**
   HTTP-01 cannot validate `.es` until public DNS points to the Gateway. Between the first DNS edit and production route/certificate readiness, clients resolving to the cluster can lose both ordinary HTTP website access and HTTPS; ACME solver paths alone remain available. The owner must accept this full-web interruption, not merely an HTTPS outage.

   Start a single 15-minute health-attempt budget at the first DNS edit. It ends only when both `.es` HTTPS URLs return the portfolio with trusted certificates and both HTTP URLs redirect correctly. Use bounded waits that fit within the remaining budget: normally at most 5 minutes for staging readiness, 5 minutes for production readiness, and 2 minutes for Gateway/Route health. Treat authoritative DNS mismatch, an unattached solver, unrecoverable Certificate/Order/Challenge errors, or invalid listener/Route references as blocking failures.

   On the first blocking failure, any individual wait expiry, or the overall deadline, stop troubleshooting and execute the abort path. Immediately issue deletion of the standalone staging Certificate if it exists and, if production listeners were applied, remove only `https-es-apex` and `https-es-www` so the Gateway shim deletes its owned production Certificate instead of recreating it. Do not collect diagnostics or wait for descendant cleanup first: restore fresh pre-cutover DNS records immediately after initiating those changes. Once DNS restoration is underway, collect remaining non-secret diagnostics from cert-manager logs/events and any remaining aborted resources outside the repository.

   With DNS restoration underway, verify both `.es` listeners are absent and both staging and production Certificate objects are `NotFound`. If the production Certificate remains after its listeners are gone, delete it manually; observe at least one further Gateway reconciliation and confirm it is not recreated. Then verify aborted `.es` CertificateRequests/Orders/Challenges and solver resources are gone, cleaning up only confirmed orphaned `.es` resources if owner-based cleanup stalls. Keep TLS Secrets and all `.com` resources untouched. Cleanup verification must never delay the DNS restoration step.

   The 15 minutes bounds only the attempt to reach health before abort; it is not a guarantee of total client outage duration. After DNS restoration, clients with cached cluster records can remain unavailable until the applicable cluster-response TTL expires. The owner must therefore accept a recovery tail of up to 300 seconds when TTL reduction succeeded or 3600 seconds otherwise, in addition to the health-attempt interval and operational propagation delay. Verify `.com` health and, while its bindings/certificates remain valid, Azure `.es` health only after authoritative agreement and applicable cache expiry.

   The only exception to immediate abort is an explicit owner decision to decline rollback and direct continued cluster diagnosis. Record that decision, the root cause, actual elapsed recovery time, and the resulting health evidence; never claim the 15-minute budget was met when this exception is used. During the 2026-12-22 implementation, the owner made this choice after a watcher false-negative, and recovery used an already valid production certificate rather than another staging order.

6. **Use fresh exports for DNS parity and rollback values.**
   The observed values (`A 20.101.2.157` and `CNAME green-stone-00367b903.3.azurestaticapps.net.`) are preflight assertions only. If the fresh `.es` export differs, stop rather than using stale design-time values. Change only the apex `A` to `195.15.193.131` and `www` `CNAME` to `guillermoortiz.es.` during cutover. Preserve MX, SPF, DKIM, verification TXT, `autoconfig`, and `autodiscover`; do not add `AAAA` or `CAA`. Capture equivalent fresh `.com` baselines so final acceptance can verify both zones.

   If Infomaniak supports per-record TTL, lower only the two `.es` web records to 300 seconds and wait the old TTL before cutover. Otherwise, account for the existing 3600-second TTL in propagation checks, rollback, and maintenance timing. Restore the original TTLs only after the final cluster cutover is stable, without changing record values.

7. **Define Azure as a limited rollback destination.**
   Record the Azure custom-domain bindings and presented certificate expiry dates during preflight. Immediate rollback restores only the fresh exported web records and verifies both `.es` URLs serve from Azure again. Keeping the verification TXT avoids unnecessary binding disruption but does not guarantee binding retention or certificate renewal after DNS moves away. Documentation must not describe this as an indefinite rollback mechanism; a fallback after the recorded validity window requires Azure revalidation/reissuance or a separate recovery plan.

8. **Phase documentation and CI activation safely.**
   Before DNS cutover, prepare the runbook with the exact fresh-export backup, bounded-abort, verification, and rollback procedure, without declaring that the cluster is already the active `.es` provider. Do not enable mandatory `.es` CI checks yet. After `.es` is live and the rollback drill has restored the cluster, update `.github/workflows/deploy.yml` to reconcile the two `.es` HTTPRoutes and require, for every `.com` and `.es` hostname, trusted HTTPS, expected portfolio HTML, `/og-image.png`, and the CV asset. Keep the localhost port-forward smoke test unchanged. Finalize `docs/public-gateway.md`, `docs/deployment.md`, and `README.md` so Azure is described only as the limited rollback destination, not the active provider.

9. **Use TTL-safe rollback evidence and run final acceptance afterward.**
   Exercise the prepared rollback before final acceptance and before enabling the four-host CI gate, or reuse an actual abort that already restored fresh-export values, verified both authoritative servers, waited the applicable prior-response TTL, and confirmed valid Azure HTTPS, unchanged mail records, and healthy `.com`. Do not require another intentional DNS flip when the owner explicitly declines it and such evidence already exists. Verify the final cluster DNS and serving state with the existing trusted production certificate, confirming verification itself triggers no additional issuance. Run the complete acceptance suite only after this final cluster state is established, including all hostnames/assets, redirects, certificate SANs, DNS parity, shared exposure, and secret audit.

## Risks / Trade-offs

- [Full `.es` web interruption during DNS cutover and ACME issuance] → Obtain explicit owner acceptance, use the 15-minute health-attempt budget and bounded substeps, and restore fresh exported records immediately on timeout or blocking failure.
- [Client outage continues after abort because of cached cluster DNS] → Include the applicable 300/3600-second TTL recovery tail in owner acceptance and verify recovery only after cached responses expire.
- [Gateway-wide staging annotation could disrupt live `.com` TLS] → Keep the Gateway annotation at `letsencrypt-production` and use a standalone staging Certificate with parent-ref annotations.
- [Staging evidence is needed if production fails] → After DNS restoration is underway, collect non-secret diagnostics from cert-manager logs/events and remaining resources; retain Secrets while removing in-flight Certificate resources to stop reconciliation.
- [DNS TTL delays propagation or rollback] → Lower only the two web-record TTLs where possible, wait the old TTL, verify both authoritative servers, and make client assertions only after applicable cached responses expire.
- [Rollback uses stale DNS values] → Treat observed values as assertions and restore only from the fresh authoritative export.
- [Azure fallback expires] → Record binding/certificate validity and time-limit the guarantee; plan revalidation/reissuance separately for later recovery.
- [Single worker remains an availability bottleneck] → Perform and record the go/no-go resilience/capacity assessment and explicit owner acceptance before production DNS changes.
- [Premature CI activation fails deployments] → Prepare documentation first, but enable mandatory `.es` checks only after cluster health and the rollback drill are complete.
- [Acceptance is invalidated by a later rollback drill] → Perform the drill before final acceptance and rerun the complete suite after the final cluster cutover.
- [Mail or verification records accidentally changed] → Export both zones before editing and compare every non-web record afterward.
- [Failed ACME attempts hit rate limits] → Confirm authoritative DNS before issuance, bound all waits, and remove or disable in-flight `.es` Certificate reconciliation on abort so neither manual nor controller retries continue.
- [Private key leakage] → Keep certificate and ACME keys only in Kubernetes Secrets and scan repository and operational output after cleanup.
- [Stale zone exports in the working tree] → Save fresh Infomaniak exports outside the repository and never trust the older Azure DNS export as rollback input.

## Migration Plan

1. **Preflight and readiness:** Capture fresh `.es` and `.com` exports and authoritative records outside the repository, assert the expected current values, record Azure binding/certificate validity and cluster/Gateway/Certificate/HTTPRoute/Service state, and verify all current sites. Assess worker health/capacity and recovery expectations; record owner acceptance. Lower only the two `.es` web-record TTLs if supported and wait the old TTL.
2. **Prepare manifests and runbook:** Add and server-side dry-run the `.es` Gateway listeners and routes. Prepare bounded-cutover and fresh-export rollback documentation without declaring the new provider active. Do not enable `.es` CI checks or change DNS yet.
3. **Bounded DNS and staging cutover:** Start the 15-minute health-attempt timer, change only the two `.es` web records, verify both authoritative servers and non-web parity, and create the standalone staging Certificate. If any wait/failure gate triggers, initiate `.es` Certificate reconciliation shutdown and restore fresh exported records immediately as defined in decision 5; collect remaining diagnostics only after DNS restoration is underway.
4. **Production routing, then staging cleanup:** Apply the production Gateway listeners and `.es` routes within bounded waits. Verify production Certificate SANs/readiness, listener/Route conditions, trusted HTTPS, redirects, assets, and `.com` health. Only then delete the staging Certificate/Secret and audit private-key handling.
5. **TTL-safe rollback evidence:** Use the documented post-success drill or the already completed actual abort/recovery evidence with authoritative and TTL checks; do not repeat an owner-declined DNS flip. Confirm the final cluster DNS and healthy serving state with the existing production certificate and no new issuance during verification.
6. **Activate routine verification and finalize documents:** Enable the four-host HTML/asset CI checks, run a trusted deployment, restore original DNS TTLs if lowered, and finalize active-provider and limited-rollback documentation.
7. **Final acceptance:** After the final cluster cutover and rollback drill, run and record the complete acceptance suite in `docs/public-gateway.md`. Do not declare acceptance before this point.

### Rollback

1. On a blocking failure or expired health-attempt budget, immediately initiate `.es` issuance shutdown: delete the standalone staging Certificate and remove any applied `.es` HTTPS listeners so the Gateway shim removes its owned production Certificate rather than recreating it. Do not collect diagnostics or wait for descendant cleanup before DNS restoration.
2. Immediately after initiating shutdown, restore the two `.es` web records from the fresh pre-cutover Infomaniak export. The observed Azure values are assertions only, not an independent rollback source.
3. With DNS restoration underway, collect remaining non-secret diagnostics from cert-manager logs/events and any remaining aborted resources, then verify both `.es` listeners and both `.es` Certificate objects are absent. Delete the production Certificate manually if it remains after listener removal, and verify it stays absent through another Gateway reconciliation. Then confirm associated `.es` ACME/solver resources are cleaned up and leave `.com` untouched.
4. Verify both DNS records on `ns11` and `ns12`, wait for applicable cached cluster responses to expire, and confirm both `.es` URLs serve from Azure while its custom-domain bindings and certificates remain valid. Record the health-attempt interval plus the TTL-dependent recovery tail rather than claiming a hard 15-minute total outage.
5. Leave MX, SPF, DKIM, verification TXT, `autoconfig`, and `autodiscover` unchanged, and verify `.com` remains healthy.
6. Keep the shared Gateway, `.com` routes, and secured `.es` TLS Secrets. An abort intentionally removes `.es` listeners and their owned production Certificate to stop retries; the separate post-success rollback drill can leave them in place. Never delete `networking/cilium-gateway-public-web`, because it carries the shared IP used by `.com`.
7. Treat rollback after the recorded Azure validity window as a separate recovery operation requiring binding/certificate revalidation or replacement, not as guaranteed by this DNS-only procedure.
