# Spec Delta

## ADDED Requirements

### Requirement: Platform ownership of public web configuration
The platform repository SHALL govern the shared public Gateway, controller bootstrap, certificate configuration, DNS procedures, and application HTTPRoutes. Application repositories SHALL NOT maintain an independent public-routing control path.

#### Scenario: Routing configuration is inspected after extraction
- **WHEN** the portfolio and shared public web configuration are inspected
- **THEN** the shared networking resources and portfolio routes have one platform-owned source of truth and the application repository cannot independently reconcile them

#### Scenario: Routing configuration moves to the platform
- **WHEN** the platform adopts the existing routing resources
- **THEN** the shared Gateway and its generated LoadBalancer Service are not intentionally recreated, its public address remains unchanged, and all four existing portfolio hostnames continue serving with trusted HTTPS

### Requirement: Application releases preserve shared public infrastructure
An ordinary application image release SHALL NOT change Cilium, cert-manager, ClusterIssuers, shared Gateway listeners or certificates, DNS records, or the shared public address. It SHALL reconcile only the registered application's platform-owned release resources and routes.

#### Scenario: Portfolio image release completes
- **WHEN** a portfolio release changes only its image digest
- **THEN** shared cluster infrastructure and DNS are unchanged, the same public address is retained, and the release is verified through all existing portfolio hostnames

#### Scenario: Release requests routing-specific change
- **WHEN** an application image release also requires a new or changed hostname, certificate, listener, or DNS destination
- **THEN** the ordinary release path does not make that change and a separately reviewed platform routing change is required
