# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-06

### Added

- Generate a PostgreSQL starting configuration for versions 10 to 19 from the operating system, workload, RAM, optional CPU and connection counts, storage type, and database size
- Show the result as a `postgresql.conf` block or as `ALTER SYSTEM` statements, with restart-required settings marked and an option to copy the warnings as comments
- Show a memory ledger that compares the sustained memory budget with the all-connections worst case and reports a verdict
- Warn about settings that can prevent startup, memory risks, and end-of-life releases, grouped by severity
- Explain every setting with its rationale, a link to the PostgreSQL documentation for the selected major version, and the sources behind it
- Share a result through a link that stores the form values in the URL
- Start from three worked example servers
- Explain the rules, the memory model, version support, and the sources on the Method page and in `docs/model.md`
- Switch between a light and a dark theme that follows the system preference, with a high-contrast variant
- Run entirely in the browser, with no backend, analytics, or account

[Unreleased]: https://github.com/rezalabs/pgbaseline/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/rezalabs/pgbaseline/releases/tag/v1.0.0
