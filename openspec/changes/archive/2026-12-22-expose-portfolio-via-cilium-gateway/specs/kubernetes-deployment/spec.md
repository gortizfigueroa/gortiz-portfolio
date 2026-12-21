# Spec Delta

## MODIFIED Requirements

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

## REMOVED Requirements

### Requirement: Deployment verification without public exposure
**Reason**: The portfolio gains controlled public web exposure, so verification can no longer be limited to localhost-only access.
**Migration**: Preserve the existing localhost smoke test and supplement it with public HTTPS verification through the `.com` test hostnames.

## ADDED Requirements

### Requirement: Deployment verification through private and public paths
Deployment verification SHALL retain the localhost port-forward smoke test and, once public routing is enabled, verify the deployed application through both `.com` HTTPS hostnames.

#### Scenario: Private smoke test succeeds
- **WHEN** a deployment finishes its rollout
- **THEN** a localhost port-forward request to the ClusterIP Service returns HTTP 200 and the portfolio HTML

#### Scenario: Public test succeeds
- **WHEN** public routing and production DNS are active
- **THEN** both `.com` HTTPS hostnames return the portfolio with valid certificates and its static assets remain reachable

#### Scenario: Public verification fails
- **WHEN** either public test hostname cannot serve the deployed portfolio correctly
- **THEN** the release is not treated as publicly verified and the documented routing rollback remains available
