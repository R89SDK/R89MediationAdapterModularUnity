# Changelog

All notable changes to the **Refinery89 Modular Mediation SDK for Unity** monorepo are
documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.6] - 2026-11-30

### Added
- Initial release of the modular monorepo distribution: 16 independently-installable Unity
  packages under `Packages/`.
- Base module: `com.refinery89.sdk.mediation-base` (Android 1.2.6, iOS 1.2.6).
- Addon modules:
  - `com.refinery89.sdk.mediation-addon-google` (Android `mediation-addon-google-nextgen` 1.0.0, iOS 1.0.0)
  - `com.refinery89.sdk.mediation-addon-r89-base` (modular, 1.0.0 on both platforms)
  - `com.refinery89.sdk.mediation-addon-r89` (non-modular, all-in-one, 1.0.0 on both platforms)
- Twelve mediation adapter modules under `com.refinery89.sdk.adapters.*` at 1.0.1 on both
  platforms (gmaAppLovin, gmaDtExchange, gmaInMobi, gmaIronSource, gmaLiftoff, gmaMeta,
  gmaMintegral, gmaMoloco, gmaPangle, gmaPubMatic, gmaTappx, gmaUnity).
- Per-adapter EDM4U dependency mappings for Android (Maven) and iOS (CocoaPods).
- Scoped third-party Maven repositories: Pangle -> gmaPangle, PubMatic -> gmaPubMatic,
  Mintegral -> gmaMintegral. The non-modular `mediation-addon-r89` includes all three.
- OpenUPM submission metadata for every package under `.openupm/` plus a submission checklist.

### Notes
- Android resolves the Google Next-Gen stack by default; iOS uses the regular Google Mobile Ads SDK.
- Requires Google Mobile Ads Unity Plugin 11.1.0+ (first version with the Android Next-Gen toggle) and Android minimum API level 24. The plugin installs the External Dependency Manager itself, so these packages do not declare it.
- Unity packages share version `1.2.6` (single Git tag `v1.2.6`). Native Android and iOS
  dependency versions are set per package.
- The all-in-one "Main SDK Route" (`com.refinery89.sdk.mediation`) is published separately.
