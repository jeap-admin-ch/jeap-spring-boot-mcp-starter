# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.30.0] - 2026-12-31

### Changed
- Update parent from 15.9.0 to 15.9.1
- update jeap-starter from 25.57.0 to 25.58.0

## [1.29.0] - 2026-12-30

### Changed
- Update parent from 15.8.0 to 15.9.0
- update jeap-starter from 25.56.0 to 25.57.0

## [1.28.0] - 2026-12-29

### Changed
- Update parent from 15.7.0 to 15.8.0
- update jeap-starter from 25.55.0 to 25.56.0

## [1.27.0] - 2026-12-29

### Changed
- Update parent from 15.6.0 to 15.7.0
- update jeap-starter from 25.54.0 to 25.55.0

## [1.26.0] - 2026-12-26

### Changed
- Update parent from 15.5.0 to 15.6.0
- update jeap-starter from 25.53.1 to 25.54.0

## [1.25.0] - 2026-12-22

### Changed
- Update parent from 15.4.1 to 15.5.0
- update jeap-starter from 25.52.0 to 25.53.1
- No changes. Republished to fix a missing artifact in the previous release.

## [1.24.0] - 2026-12-21

### Changed
- Update parent from 15.3.0 to 15.4.1
- update jeap-starter from 25.51.0 to 25.52.0

## [1.23.0] - 2026-12-19

### Changed
- Update parent from 15.2.0 to 15.3.0
- update jeap-starter from 25.50.0 to 25.51.0

## [1.22.0] - 2026-12-18

### Changed
- Update parent from 15.1.1 to 15.2.0
- update jeap-starter from 25.49.0 to 25.50.0

## [1.21.0] - 2026-12-16

### Changed
- Update parent from 15.1.0 to 15.1.1
- update jeap-starter from 25.48.0 to 25.49.0

## [1.20.0] - 2026-12-15

### Changed
- Update parent from 15.0.0 to 15.1.0
- update jeap-starter from 25.47.1 to 25.48.0

## [1.19.1] - 2026-12-15
### Changed
- update jeap-starter from 25.47.0 to 25.47.1
- security-starter: read the client id of access tokens from the claims `client_id`, `azp` and `clientId` (in this order) instead of from `clientId` only. `JeapAuthenticationToken.getClientId()` and the log messages about tokens without an audience now also provide the client id for user tokens issued by Keycloak.
- security-starter: the log message about a token with a non-matching audience now identifies the token (issuer, subject, client id, context, audience).

## [1.19.0] - 2026-12-12

### Changed
- Update parent from 14.1.0 to 15.0.0
- update jeap-starter from 25.46.0 to 25.47.0

## [1.18.0] - 2026-12-11
### Changed
- update jeap-starter from 25.45.0 to 25.46.0
- security-starter: suppress Bearer authentication error descriptions by default (`suppress-error-description: false` opts out); retain suppressed diagnostics at DEBUG when INFO failure logging is disabled (ALVA-486).

## [1.17.0] - 2026-12-11

### Changed
- Update parent from 14.0.0 to 14.1.0
- update jeap-starter from 25.44.0 to 25.45.0

## [1.16.0] - 2026-12-10

### Changed
- Update parent from 13.5.0 to 14.0.0
- update jeap-starter from 25.43.2 to 25.44.0

## [1.15.1] - 2026-12-10
### Changed
- update jeap-starter from 25.43.0 to 25.43.2
- postgresql-aws-starter: fix Sonar code smell (empty methods) in the NullParameterRoundtripProbe test helper

## [1.15.0] - 2026-12-09

### Changed
- Update parent from 13.4.0 to 13.5.0
- update jeap-starter from 25.42.0 to 25.43.0

## [1.14.0] - 2026-12-08

### Changed
- Update parent from 13.3.0 to 13.4.0
- update jeap-starter from 25.41.0 to 25.42.0

## [1.13.0] - 2026-12-07

### Changed
- Update parent from 13.2.0 to 13.3.0
- update jeap-starter from 25.40.0 to 25.41.0

## [1.12.0] - 2026-12-05

### Changed
- Update parent from 13.1.0 to 13.2.0
- update jeap-starter from 25.39.0 to 25.40.0

## [1.11.0] - 2026-12-04

### Changed
- Update parent from 13.0.0 to 13.1.0
- update jeap-starter from 25.38.0 to 25.39.0

## [1.10.0] - 2026-12-03

### Changed
- Update parent from 12.0.1 to 13.0.0
- update jeap-starter from 25.37.0 to 25.38.0
- Security starter IT support (`jeap-spring-boot-security-starter-it`): depend on `io.rest-assured:json-path-gpath`
  explicitly, as REST Assured 7 no longer brings a JSON path engine along with `rest-assured`.

## [1.9.0] - 2026-12-01

### Changed
- Update parent from 12.0.0 to 12.0.1
- Publish releases to Maven Central again
- update jeap-starter from 25.35.0 to 25.37.0

## [1.8.0] - 2026-11-25

### Changed
- Update parent from 11.17.0 to 12.0.0
- update jeap-starter from 25.34.0 to 25.35.0
- Application starter: adapt the reverse proxy defaults to Spring Boot 4.2. The forwarded header strategy now
  defaults to `server.request.header.forwarded.strategy=web-server` (replacing the deprecated
  `server.forward-headers-strategy=NATIVE`), and only if the application sets neither of the two properties itself,
  so an application's own setting of either property is respected (Spring Boot refuses to start if both are set).
  The `server.tomcat.use-relative-redirects=true` default was dropped, as Spring Boot defaults to relative redirects.

## [1.7.0] - 2026-11-21

### Changed
- Update parent from 11.16.0 to 11.17.0
- update jeap-starter from 25.33.0 to 25.34.0

## [1.6.0] - 2026-11-19

### Changed
- Update parent from 11.15.0 to 11.16.0
- update jeap-starter from 25.32.0 to 25.33.0

## [1.5.0] - 2026-11-17

### Changed
- Update parent from 11.14.0 to 11.15.0
- update jeap-starter from 25.31.0 to 25.32.0

## [1.4.0] - 2026-11-14

### Changed
- Update parent from 11.13.0 to 11.14.0
- update jeap-starter from 25.30.0 to 25.31.0

## [1.3.0] - 2026-11-10

### Changed
- Update parent from 11.12.0 to 11.13.0
- update jeap-starter from 25.29.0 to 25.30.0

## [1.2.0] - 2026-11-09

### Changed
- Update parent from 11.11.0 to 11.12.0
- update jeap-starter from 25.28.0 to 25.29.0

## [1.1.0] - 2026-11-03

### Changed
- Update parent from 11.10.0 to 11.11.0
- update jeap-starter from 25.27.0 to 25.28.0

## [1.0.0] - 2026-11-03

### Added

- Initial starter setup
