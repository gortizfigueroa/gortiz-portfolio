# public-web-routing Specification

## Purpose

Provides shared, secure public web access to applications running on the Infomaniak KaaS cluster, with reusable hostname routing, public DNS, and automated certificate management.

## Requirements

### Requirement: Shared public web entry point
The cluster SHALL expose public web applications through one shared load-balancer address while application backend Services remain ClusterIP and are not exposed through NodePort or individual public load balancers.

#### Scenario: Entry point becomes ready
- **WHEN** the shared public routing configuration is reconciled
- **THEN** it reports a ready state and one externally reachable IP address shared by the configured web hostnames

#### Scenario: Backend remains private
- **WHEN** the portfolio routing configuration is applied
- **THEN** the portfolio Service remains ClusterIP with no NodePort and no dedicated public load balancer

### Requirement: Portfolio test hostname routing
The system SHALL route `guillermo-ortiz.com` and `www.guillermo-ortiz.com` to the portfolio backend without enabling a catch-all route for unrelated hostnames.

#### Scenario: Apex serves the portfolio
- **WHEN** a client requests `/` from `https://guillermo-ortiz.com`
- **THEN** the portfolio backend returns its HTML successfully

#### Scenario: WWW serves the portfolio
- **WHEN** a client requests `/` from `https://www.guillermo-ortiz.com`
- **THEN** the same portfolio backend returns its HTML successfully

#### Scenario: Unconfigured hostname is rejected
- **WHEN** a request reaches the shared entry point with an unconfigured HTTP Host or TLS SNI value
- **THEN** it is not routed to the portfolio backend

### Requirement: Automated HTTPS certificates
Public web certificates SHALL be issued and renewed automatically, and certificate private keys SHALL remain in Kubernetes Secrets rather than repository files or deployment logs.

#### Scenario: Certificate covers both test hostnames
- **WHEN** the production certificate becomes ready
- **THEN** it is valid for both `.com` web hostnames and browsers can validate HTTPS for each hostname

#### Scenario: Plain HTTP is upgraded
- **WHEN** a client requests either test hostname over plain HTTP
- **THEN** the entry point redirects the request to HTTPS on the same hostname

#### Scenario: Private key handling is audited
- **WHEN** repository contents and deployment output are reviewed
- **THEN** they contain no certificate private key material

### Requirement: Web DNS preserves mail configuration
The `.com` DNS change SHALL add only the public web records required for the shared entry point and SHALL preserve all existing mail and email-authentication records.

#### Scenario: Web records resolve correctly
- **WHEN** public DNS is queried after the web cutover
- **THEN** the apex resolves to the shared entry-point IP and `www` resolves to the same web destination

#### Scenario: Mail records remain intact
- **WHEN** the `.com` zone is compared with its pre-change export
- **THEN** MX, SPF, DKIM, autoconfig, and autodiscover values are unchanged

#### Scenario: Live production domain is untouched
- **WHEN** the `.com` test is completed
- **THEN** `guillermoortiz.es` and `www.guillermoortiz.es` retain their previous DNS destinations and continue serving normally

### Requirement: Public routing can be withdrawn safely
The system SHALL allow the `.com` public web test to be removed or rolled back without deleting application mail DNS records or changing the live `.es` website.

#### Scenario: Web test is rolled back
- **WHEN** the `.com` web records or public routes are removed during rollback
- **THEN** mail DNS remains intact and the `.es` website continues serving from its existing provider
