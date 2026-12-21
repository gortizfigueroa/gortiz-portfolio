# Public Gateway

This runbook covers the shared Cilium Gateway and the `guillermo-ortiz.com` public test. The live `.es` website, registrar settings, and all mail records are outside this change.

## Cilium ownership model

Cilium is managed by KaaS, but its public API exposes no Cilium settings. The owner explicitly chose an IaC-owned ConfigMap patch instead of waiting for a provider-supported configuration path.

`k8s/bootstrap/cilium-gateway-configmap.yaml` manages only the fields required by Cilium's Gateway/Envoy configuration:

```yaml
data:
  enable-gateway-api: "true"
  enable-envoy-config: "true"
  bpf-lb-algorithm-annotation: "true"
  bpf-lb-sock-hostns-only: "true"
```

Apply it with the dedicated `portfolio-gateway` server-side field manager. If an existing Helm-owned field must change value, first verify the exact diff and then add `--force-conflicts` to take ownership only of the fields in this narrow patch. Do not replace the full ConfigMap and do not run an upstream Cilium Helm upgrade. KaaS reconciliation or upgrades may overwrite these fields; detect and reapply the patch if that happens. If this becomes a maintenance burden, evaluate the provider-supported alternative.

## Cilium activation

Directly enabling the ConfigMap field does not render the Helm chart's companion resources. The repository therefore also contains:

- `k8s/bootstrap/cilium-gateway-rbac.yaml`: additive operator permissions and binding, leaving the KaaS-managed ClusterRole untouched.
- `k8s/bootstrap/cilium-gatewayclass.yaml`: the `cilium` GatewayClass using `io.cilium/gateway-controller`.
- The Cilium `v1.20.5` `CiliumEnvoyConfig` CRD, installed from `pkg/k8s/apis/cilium.io/client/crds/v2/ciliumenvoyconfigs.yaml` in the upstream Cilium repository.

Apply the ConfigMap patch and companion resources with the same `portfolio-gateway` field manager, then perform controlled restarts:

```bash
kubectl --context "$KUBE_CONTEXT" apply --server-side \
  --field-manager=portfolio-gateway \
  -f k8s/bootstrap/cilium-gateway-configmap.yaml
kubectl --context "$KUBE_CONTEXT" apply --server-side \
  --field-manager=portfolio-gateway \
  -f k8s/bootstrap/cilium-gateway-rbac.yaml
kubectl --context "$KUBE_CONTEXT" apply --server-side \
  --field-manager=portfolio-gateway \
  -f k8s/bootstrap/cilium-gatewayclass.yaml
kubectl --context "$KUBE_CONTEXT" apply --server-side \
  --field-manager=portfolio-gateway \
  -f https://raw.githubusercontent.com/cilium/cilium/v1.20.5/pkg/k8s/apis/cilium.io/client/crds/v2/ciliumenvoyconfigs.yaml

kubectl --context "$KUBE_CONTEXT" -n kube-system rollout restart deployment/cilium-operator
kubectl --context "$KUBE_CONTEXT" -n kube-system rollout status deployment/cilium-operator --timeout=240s
kubectl --context "$KUBE_CONTEXT" -n kube-system rollout restart daemonset/cilium
kubectl --context "$KUBE_CONTEXT" -n kube-system rollout status daemonset/cilium --timeout=360s
```

The expected result is `enable-gateway-api=true`, healthy Cilium/Envoy workloads, `cilium` GatewayClass `Accepted=True`, no operator `level=error` entries, and no change to the portfolio ClusterIP Service.

## Gateway API CRDs

Install the Standard `v1.6.3` resources required by Cilium 1.20 before starting cert-manager. Do not substitute a newer unverified bundle.

```bash
version=v1.6.3
base="https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${version}/config/crd/standard"
resources=(gatewayclasses gateways httproutes referencegrants grpcroutes backendtlspolicies tlsroutes)

for resource in "${resources[@]}"; do
  kubectl --context "$KUBE_CONTEXT" apply \
    --server-side \
    --field-manager=portfolio-gateway \
    -f "${base}/gateway.networking.k8s.io_${resource}.yaml"
  kubectl --context "$KUBE_CONTEXT" wait \
    --for=condition=Established \
    "crd/${resource}.gateway.networking.k8s.io" \
    --timeout=120s
done
```

The CRDs were installed successfully on 2026-12-21, including `gatewayclasses`, `gateways`, `httproutes`, and `referencegrants`.

## Observed baseline

- Kubernetes: `v1.37.2`
- Cilium: `v1.20.5`
- `kube-proxy-replacement=true`
- `enable-l7-proxy=true`
- `enable-gateway-api` was unset before the patch
- The portfolio Service is `portfolio/portfolio` of type `ClusterIP`
- No Gateway API CRDs or public application LoadBalancer Services existed initially

The effective pre-change ConfigMap was saved outside the repository at:

```text
/tmp/opencode/gortiz-portfolio/cilium-config-pre-gateway-20261221T160251Z.yaml
```

Keep this backup until the change and rollback review are complete. It is provider state, not an IaC source file.

## Patch validation and application

Use the administrator context explicitly:

```bash
export KUBE_CONTEXT=pck-cputeag-admin@pck-cputeag

kubectl --context "$KUBE_CONTEXT" apply \
  --server-side \
  --field-manager=portfolio-gateway \
  --dry-run=server \
  -f k8s/bootstrap/cilium-gateway-configmap.yaml
```

The dry-run must preserve every existing data field and add only the required Gateway/Envoy settings above. After review, task 2.1 applies the same manifest without `--dry-run=server` and performs controlled restarts.

To detect later drift:

```bash
kubectl --context "$KUBE_CONTEXT" -n kube-system \
  get configmap cilium-config \
  -o jsonpath='{.data.enable-gateway-api}{"\n"}'
```

The expected value is `true`. An empty or different value means the patch is absent and must be investigated before public routing is trusted. After reviewing the diff, reapply the repository patch with `--force-conflicts` to reclaim only the fields managed here, then verify Cilium/Envoy health again.

## cert-manager installation

The pinned installation is cert-manager `v1.22.0`, which supports and is tested against Kubernetes 1.37. Its values are versioned in `k8s/cert-manager/values.yaml` and enable CRDs plus `config.gatewayAPI.enabled=true`; Prometheus is disabled to keep the worker lightweight.

```bash
helm upgrade --install cert-manager \
  oci://quay.io/jetstack/charts/cert-manager \
  --version v1.22.0 \
  --namespace cert-manager \
  --create-namespace \
  --kube-context "$KUBE_CONTEXT" \
  --values k8s/cert-manager/values.yaml \
  --wait \
  --timeout 5m
```

The startup API check creates a temporary Job and removes it after success. Successful installation is confirmed by `STATUS: deployed`, Ready controller/webhook/CA-injector workloads, a `Job completed` event for `cert-manager-startupapicheck`, and this controller log:

```text
enabling the sig-network Gateway API certificate-shim and HTTP-01 solver
```

The clean installation completed on 2026-12-21 with all three workloads Ready, the startup Job completed, and Gateway integration initialized. Memory PSI on the replacement worker was zero at verification time.

## ACME ClusterIssuers

`k8s/cert-manager/cluster-issuers.yaml` defines two account-specific issuers, both using the `gatewayHTTPRoute` HTTP-01 solver:

| Name | ACME directory | Account Secret |
|---|---|---|
| `letsencrypt-staging` | `https://acme-staging-v02.api.letsencrypt.org/directory` | `letsencrypt-staging-account` |
| `letsencrypt-production` | `https://acme-v02.api.letsencrypt.org/directory` | `letsencrypt-production-account` |

```bash
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/cert-manager/cluster-issuers.yaml
kubectl --context "$KUBE_CONTEXT" wait --for=condition=Ready \
  clusterissuer/letsencrypt-staging --timeout=180s
kubectl --context "$KUBE_CONTEXT" wait --for=condition=Ready \
  clusterissuer/letsencrypt-production --timeout=180s
```

Both issuers registered successfully and reported `Ready=True` on 2026-12-21. Account private keys remain in the named Kubernetes Secrets and are never printed by this runbook.

## Shared Gateway and address

`k8s/networking/namespaces.yaml` creates/labels `networking`, `portfolio`, and `cert-manager` with `gateway.networking/access: public-web`. `k8s/networking/gateway.yaml` declares the shared HTTP Gateway; only explicitly labelled namespaces can attach routes.

```bash
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/networking/namespaces.yaml
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/networking/gateway.yaml
kubectl --context "$KUBE_CONTEXT" -n networking get gateway public-web
kubectl --context "$KUBE_CONTEXT" -n networking get service cilium-gateway-public-web
```

The shared Gateway is `Accepted=True` and `Programmed=True`. Its single public address is:

```text
195.15.193.131
```

The generated Service is `networking/cilium-gateway-public-web` of type `LoadBalancer`. The portfolio Service remains `portfolio/portfolio` of type `ClusterIP`; there is no application-owned public load balancer.

## Portfolio HTTPRoute and direct-IP verification

`k8s/networking/portfolio-httproute.yaml` attaches `guillermo-ortiz.com` and `www.guillermo-ortiz.com` to the shared Gateway and forwards `/` to the existing ClusterIP Service.

```bash
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/networking/portfolio-httproute.yaml

ip=195.15.193.131
curl --fail -H 'Host: guillermo-ortiz.com' "http://$ip/"
curl --fail -H 'Host: www.guillermo-ortiz.com' "http://$ip/"
curl -o /dev/null -w '%{http_code}\n' -H 'Host: unknown.example' "http://$ip/"
```

Both named hosts return HTTP 200 and the portfolio HTML. An unknown host returns HTTP 404 rather than reaching the portfolio. The HTTPRoute reports `Accepted=True` and `ResolvedRefs=True`, and the portfolio Service remains ClusterIP.

## `.com` web DNS records

In Infomaniak Manager, open **Domains → guillermo-ortiz.com → DNS Zone** and add only these records through **Simple Mode**:

| Type | Source | Target/value | TTL |
|---|---|---|---|
| `A` | Leave blank for the apex | `195.15.193.131` | `3600` |
| `CNAME` | `www` | `guillermo-ortiz.com.` | `3600` |

Do not add AAAA and do not modify MX, SPF, DKIM, `autoconfig`, or `autodiscover`. Do not change any `.es` record. After saving, both Infomaniak authoritative servers must return the new web records before ACME HTTP-01 can succeed.

The records were saved and verified on 2026-12-21: both nameservers return `195.15.193.131` for the apex and `guillermo-ortiz.com.` for `www`, no AAAA exists, and every mail record remains byte-for-byte equivalent to the export. Both `.es` URLs returned HTTP 200 with valid TLS after the change.

## Staged certificate validation

The shared Gateway in `k8s/networking/gateway.yaml` currently annotates `cert-manager.io/cluster-issuer` and defines two HTTPS listeners, one for each `.com` hostname. Both listeners reference the same staging Secret so cert-manager creates one SAN certificate.

```bash
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/networking/gateway.yaml
kubectl --context "$KUBE_CONTEXT" -n networking get certificate guillermo-ortiz-com-staging-tls
```

Staging validation succeeded: temporary ACME solver HTTPRoutes attached, `guillermo-ortiz-com-staging-tls` became `Ready=True` with both DNS names, both HTTPS listeners reported `ResolvedRefs=True`, and both HTTPS URLs returned the portfolio with the staging certificate. Browser trust is validated separately with the production certificate.

## Production certificate and redirects

The Gateway now uses `letsencrypt-production` and the production Secret `guillermo-ortiz-com-tls`. `portfolio-httproute.yaml` attaches application traffic only to the two HTTPS listeners, while `portfolio-http-redirect.yaml` attaches the HTTP listener and redirects normal requests to the same hostname over HTTPS. More-specific ACME challenge routes take precedence during issuance and renewal.

```bash
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/networking/gateway.yaml
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/networking/portfolio-httproute.yaml
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway \
  -f k8s/networking/portfolio-http-redirect.yaml
```

Production validation succeeded: `guillermo-ortiz-com-tls` is `Ready=True` with both SANs, both HTTPS hostnames return the portfolio with trusted certificates, both HTTP hostnames return a same-host `302` HTTPS redirect, and `/og-image.png` plus the CV PDF return HTTP 200.

## Staging cleanup and secret audit

After production issuance, remove only the temporary staging Certificate and Secret. Keep `letsencrypt-staging` available for future validation and keep the production Secret untouched.

```bash
kubectl --context "$KUBE_CONTEXT" -n networking \
  delete certificate guillermo-ortiz-com-staging-tls --ignore-not-found
kubectl --context "$KUBE_CONTEXT" -n networking \
  delete secret guillermo-ortiz-com-staging-tls --ignore-not-found
kubectl --context "$KUBE_CONTEXT" -n networking get secret guillermo-ortiz-com-tls
```

The staging cleanup completed successfully. `guillermo-ortiz-com-tls` remains a `kubernetes.io/tls` Secret in `networking`, both production HTTPS URLs still return 200, and no certificate, ACME, or OpenSSH private-key material was found in the repository or operational output files.

## LoadBalancer cost and IP lifecycle

Cilium creates a LoadBalancer Service for the shared Gateway. Infomaniak bills the resulting public load balancer and public IP. Keep one shared Gateway/LoadBalancer for all application routes.

Do not delete the generated Service during ordinary application rollback: deleting it also deletes the billable load balancer/public IP, and a replacement may receive a different address. Removing a test HTTPRoute does not release the shared address.

## Routine operations

Use these read-only checks after deployments and after any Cilium or KaaS upgrade:

```bash
kubectl --context "$KUBE_CONTEXT" -n networking get gateway public-web
kubectl --context "$KUBE_CONTEXT" -n networking get service cilium-gateway-public-web
kubectl --context "$KUBE_CONTEXT" -n networking get certificate guillermo-ortiz-com-tls
kubectl --context "$KUBE_CONTEXT" -n portfolio get httproute
curl -f https://guillermo-ortiz.com/
curl -f https://www.guillermo-ortiz.com/
```

The expected state is one Gateway address, `Accepted=True`, `Programmed=True`, valid listener references, a production Certificate with both DNS names, and HTTP 200 from both hostnames. Routine application CI reconciles only the two portfolio HTTPRoutes; it does not reinstall shared controllers.

## Cilium drift reapplication

If the drift check shows that KaaS reset a required value, first compare the effective ConfigMap with the repository backup and `k8s/bootstrap/cilium-gateway-configmap.yaml`. Reapply only the reviewed fields:

```bash
kubectl --context "$KUBE_CONTEXT" apply \
  --server-side --field-manager=portfolio-gateway --force-conflicts \
  -f k8s/bootstrap/cilium-gateway-configmap.yaml
kubectl --context "$KUBE_CONTEXT" -n kube-system rollout restart deployment/cilium-operator
kubectl --context "$KUBE_CONTEXT" -n kube-system rollout status deployment/cilium-operator --timeout=240s
kubectl --context "$KUBE_CONTEXT" -n kube-system rollout restart daemonset/cilium
kubectl --context "$KUBE_CONTEXT" -n kube-system rollout status daemonset/cilium --timeout=360s
```

Recheck `enable-gateway-api`, `enable-envoy-config`, the GatewayClass, and public HTTPS before treating the entry point as healthy.

## Troubleshooting

| Symptom | Investigation |
|---|---|
| Gateway has no address | Check the `cilium` GatewayClass, `networking/cilium-gateway-public-web`, Cilium operator logs, and OpenStack cloud-controller logs. |
| Empty reply or connection reset | Verify `enable-envoy-config=true`, required socket-LB settings, `networking/cilium-gateway-public-web` CiliumEnvoyConfig, and Cilium/Envoy health. |
| `404` instead of portfolio | Check both hostnames, HTTPRoute parent conditions, the `gateway.networking/access=public-web` namespace label, and listener attachment. |
| Certificate does not become Ready | Check apex/www DNS on both Infomaniak servers, public port 80, solver HTTPRoutes, `kubectl describe certificate`, Orders, and Challenges. |
| HTTPS works only after a Secret change | Wait for Envoy to receive the new configuration and confirm listener `ResolvedRefs=True` before retrying. |
| Public behavior changes after KaaS reconciliation | Run the Cilium drift check and reapply only the repository-owned fields as documented above. |

## `.com` routing rollback

Withdraw only the portfolio application route, leaving the shared Gateway/IP, production certificate, mail DNS, and `.es` untouched:

```bash
kubectl --context "$KUBE_CONTEXT" -n portfolio delete httproute portfolio-com
ip=195.15.193.131
curl --insecure -o /dev/null -w '%{http_code}\n' "https://guillermo-ortiz.com/"
```

The expected result is `404`. The independent HTTP redirect route may still return `302`; that does not expose the application. Restore the application route and verify HTTPS 200:

```bash
kubectl --context "$KUBE_CONTEXT" apply -f k8s/networking/portfolio-httproute.yaml
curl --fail "https://guillermo-ortiz.com/"
```

Do not delete `networking/cilium-gateway-public-web` during rollback. If the entire test is being decommissioned, remove only the apex A and `www` CNAME records after removing the route; never remove MX, SPF, DKIM, `autoconfig`, or `autodiscover`.

## Safety boundaries

- Do not add NodePort or host-network exposure.
- Do not change `guillermoortiz.es` DNS or its Azure Static Web App.
- Do not change `.com` MX, SPF, DKIM, `autoconfig`, or `autodiscover`.
- Keep certificate and ACME private keys only in Kubernetes Secrets, never in this repository or deployment logs.

## Acceptance results (2026-12-22)

The complete acceptance suite passed:

| Check | Result |
|---|---|
| `guillermo-ortiz.com` HTTPS | HTTP 200 with a trusted production certificate and portfolio HTML |
| `www.guillermo-ortiz.com` HTTPS | HTTP 200 with a trusted production certificate and portfolio HTML |
| HTTP-to-HTTPS redirects | Both hostnames return `302` to the same hostname over HTTPS |
| Unknown host | HTTP 404; TLS/SNI handling rejects the connection rather than serving the portfolio |
| Shared exposure | Exactly one `LoadBalancer`, `networking/cilium-gateway-public-web`, at `195.15.193.131`; no NodePort Services |
| Gateway status | `Accepted=True`, `Programmed=True` |
| Certificate | Production `Ready=True` with both `.com` DNS names |
| Mail DNS | MX, SPF, DKIM, `autoconfig`, and `autodiscover` match the export on `ns11` and `ns12`; no AAAA, CAA, or DMARC was introduced |
| Existing production site | Both `.es` URLs return HTTP 200 with valid TLS |
| Trusted CI deployment | Localhost HTTP 200 and public HTTPS 200 through both `.com` hostnames |
| Route rollback | Deleting only `portfolio-com` produced HTTPS 404 on both `.com` names; restoring it returned both to HTTP 200 while `195.15.193.131` stayed unchanged. MX, SPF, DKIM, `autoconfig`, `autodiscover`, and the `.es` site remained healthy. |
