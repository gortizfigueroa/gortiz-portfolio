# Proposal

## Why

The portfolio is deployed to the Infomaniak KaaS cluster but is reachable only through a manual localhost port-forward, so the deployment cannot serve real users. The unused web names `guillermo-ortiz.com` and `www.guillermo-ortiz.com` provide a low-risk way to validate shared public routing and TLS before any cutover of the live `.es` site.

## What Changes

- Enable Cilium Gateway API through a repository-owned declarative ConfigMap patch and one shared Infomaniak public load balancer, explicitly accepting possible managed-Cilium configuration drift.
- Install and configure cert-manager to automate ACME certificates, including one certificate covering the `.com` apex and `www` hostnames.
- Add a shared Gateway and a portfolio HTTPRoute that serves both `.com` web hostnames from the existing ClusterIP Service.
- Add only the required `.com` website DNS records while preserving its MX, SPF, DKIM, and mail-discovery records.
- Validate public HTTPS, application behavior, certificate renewal readiness, rollback, and continued email DNS configuration.
- Replace the deployment's private-only exposure requirement with controlled public access through the shared Gateway; the application Service itself remains ClusterIP and no NodePort is introduced.
- Keep the live `guillermoortiz.es` website, all registrar settings, email service configuration, and future application deployments out of scope.

## Capabilities

### New Capabilities

- `public-web-routing`: Shared HTTP/HTTPS entry-point behavior, hostname-based application routing, public web DNS, and automated certificate issuance for applications on the Infomaniak KaaS cluster.

### Modified Capabilities

- `kubernetes-deployment`: The portfolio Service remains ClusterIP but is no longer restricted to localhost-only access; public verification through the `.com` test hostnames supplements the existing port-forward deployment check.

## Impact

- **Kubernetes:** Gateway API CRDs, a repository-owned field patch to the KaaS-managed Cilium ConfigMap, cert-manager, a networking namespace, Gateway and HTTPRoute resources, and the generated LoadBalancer Service.
- **Infrastructure:** One billable Infomaniak public load balancer and public IP; the single-worker cluster remains the application data plane.
- **DNS:** `guillermo-ortiz.com` gains an apex A record and a `www` CNAME; existing mail records remain unchanged.
- **Repository:** Kubernetes manifests, bootstrap/configuration documentation, deployment validation, and rollback guidance. No application source or image-build change is expected.
- **Unaffected production paths:** Azure Static Web Apps continues serving `guillermoortiz.es`; neither its DNS records nor its deployment workflow is cut over by this change.
