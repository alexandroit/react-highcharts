# Changelog

## 19.1.8 - 2026-12-18

- Development and build dependencies moved to fixed releases: `vite` 8.4.4 (CVE-2026-140097).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 4).

## 19.1.7 - 2026-11-04

- Preserve the original React version recorded in the historical 19.1.0 README changelog.
- Keep current React 19.3.1 validation and current release metadata separate from historical notes.

## 19.1.6 - 2026-11-04

- Refresh the current framework and compatible build/test dependencies.
- Validate normal installs, updates, and the maintained documentation with zero known npm audit vulnerabilities.
- Synchronize the current package documentation and release metadata.

All notable changes to `@stackline/react-highcharts` are documented here.

## Unreleased

## 19.1.5 - 2026-11-04

- Require patched Highcharts 11.4.9, 12.6.2, or 13.1.1 and verify each supported major in installed-consumer tests. Applications must update their Highcharts dependency and lockfile.
- Refresh affected development dependencies and run CI and provenance publishing on patched Node.js 22.23.4 / 24.22.2.
- Validate the React 19 documentation against the package being built and replace a stale hardcoded package-version assertion.

## 19.1.2 - 2026-09-28

- Organize package documentation, preserve examples and compatibility guidance, and add verified Stackline community links.
- Add precise Stackline discovery metadata and standardize GitHub release tooling on Node 24.20.0 and npm 11.19.0.
- Fail closed on registry lookup errors and use the reviewed GitHub artifact workflow for public npm releases.


- Updated the React 17 and React 18 documentation apps to the same patched
  Vite 8.2 toolchain as React 19, committed reproducible lockfiles, and added
  every supported demo line to the browser CI job.
- Moved exact-version dependency records to `package.fixture.json`, repaired
  their validators, and added an offline catalog contract to keep historical
  metadata out of active dependency alerts.

## 19.1.1 - 2026-08-30

- Validate React 19.2.8 and React DOM 19.2.8 with Highcharts 13.0.2.
- Extend only the tested Highcharts peer ceiling; the component, helper, and
  TypeScript APIs are unchanged.
- Verify direct production installs without warnings or known audit findings.

## 19.1.0 - 2026-08-19

- Validate the current line with React 19.2.8, React DOM 19.2.8, and Highcharts 13.0.1.
- Keep the existing React 19 wrapper API while extending the tested Highcharts peer ceiling to 13.0.1.
- Keep public update argument declarations compatible with the historical Highcharts 6 type package.
- Keep imperative refs connected to the live chart and container instead of snapshotting their initial values.
- Apply every consecutive immutable update instead of skipping the update after a chart recreation.
- Add DOM lifecycle, module idempotency, package, audit, and real-browser documentation contracts.
- Update the React 19 docs toolchain to a supported Vite 8 line and remove known Vite/esbuild advisories.
- Keep TypeScript 5.9 for stable declaration generation after validating that the current TypeScript 7 release is not yet compatible with tsup's declaration worker.

## 19.0.0 - 2026-06-20

- Publish the maintained React 19 package family.
