# Spec Delta

## MODIFIED Requirements

### Requirement: Deployment verification through private and public paths
Deployment verification SHALL retain the localhost port-forward smoke test and, once public routing is enabled, verify the deployed application through both `.com` HTTPS hostnames and both `.es` HTTPS hostnames.

#### Scenario: Private smoke test succeeds
- **WHEN** a deployment finishes its rollout
- **THEN** a localhost port-forward request to the ClusterIP Service returns HTTP 200 and the portfolio HTML

#### Scenario: Public test succeeds
- **WHEN** public routing and production DNS are active
- **THEN** `guillermo-ortiz.com`, `www.guillermo-ortiz.com`, `guillermoortiz.es`, and `www.guillermoortiz.es` each return the deployed portfolio HTML over HTTPS with valid certificates, and `/og-image.png` plus the CV asset are reachable through every hostname

#### Scenario: Public verification fails
- **WHEN** any configured public HTTPS hostname or required representative asset cannot serve the deployed portfolio correctly
- **THEN** the release is not treated as publicly verified and the documented routing or time-limited DNS rollback remains available
