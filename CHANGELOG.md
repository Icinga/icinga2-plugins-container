# Changelog

All notable changes to this project will be documented in this file.

<!--
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
-->

## Unreleased
<!--
Types of changes:

- Added       for new features.
- Changed     for changes in existing functionality.
- Deprecated  for soon-to-be removed features.
- Removed     for now removed features.
- Fixed       for any bug fixes.
- Security    in case of vulnerabilities
-->

## 0.4.0 - 2026-12-08
### Changed
- Update `check_ssl_cert` from 2.103.6 to 2.103.8.

### Fixed
- `check_postgres`: install missing runtime dependencies `perl` and `postgresql-client`.

## 0.3.0 - 2026-11-20
### Changed
- Image tags now suffix the Debian version, e.g., `1.2.3-trixie`.
- Update `check_ssl_cert` from 2.103.4 to 2.103.6.

## 0.2.0 - 2026-11-11
### Changed
- Restructured container image, output under `/usr/lib/nagios/plugins/`.

## 0.1.0 - 2026-11-09
First tagged version, mostly to get the Icinga 2 PR going forward.

### Added
- First working version.
