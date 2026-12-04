# Agent instructions

These instructions apply throughout the repository. Read the [README](README.md) for product
context, [docs/BUILDING.md](docs/BUILDING.md) for the toolchain, [docs/FORKS.md](docs/FORKS.md)
for fork obligations, and [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) before changing
contribution or translation workflows.

## Project

ZTune is a GPL-3.0-only Android music app and an independent fork based on InterTune, OuterTune,
and InnerTune. The Android app is in `app`; shared functionality is split across Gradle modules
such as `innertube`, `sabr`, `kugou`, `lrclib`, `lastfm`, `listenbrainz`, `fingerprint`, and `mix`.
Check `settings.gradle.kts` and the owning module before making cross-module changes.

## Preserve project invariants

- Keep the product name, icon, Android application ID and namespace as ZTune / `dev.ztune.app`.
  Debug and preview builds intentionally use `.debug` and `.preview` suffixes.
- Kotlin source packages remain `com.dd3boh.outertune`; generated `R` and `BuildConfig` classes
  use `dev.ztune.app`. Do not bulk-rename source packages or use relative manifest component names
  without updating every dependent reference and verifying the resulting manifest.
- Preserve functionality unless the request explicitly changes it. Treat old names in source
  packages, database formats, protocol namespaces, migration/import code, and compatibility tests
  as potentially intentional; do not replace them mechanically.
- ZTune is a fork: retain accurate upstream attribution, all copyright headers, third-party
  notices, and GPL-3.0-only requirements. Do not relabel upstream work as original ZTune work,
  remove notices, or commit built APKs.
- Follow [docs/FORKS.md](docs/FORKS.md) for service ownership. Use ZTune-owned destinations or
  disable upstream-owned services when changing them. Preserve `BuiltInKeys` signature checks and
  existing opt-in/official-build guards; never make upstream credentials or services available to
  unsigned ZTune builds. Keep historical upstream links only where their purpose is explicit.

## Change and test carefully

- Make the smallest change in the module that owns the behavior. Follow neighboring Kotlin,
  Compose, Gradle, and resource patterns; update directly related tests and documentation.
- Database schema changes must include a migration from the previous version and appropriate
  migration tests. State clearly whether the database version must increase.
- Follow [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) for strings: ZTune-specific source
  strings belong in `strings-ot.xml`; strings ported from upstream belong in `strings.xml`.
  Do not manually edit translated locales; use Weblate. English changes must also account for
  `values-en-rCA`, which supplies English to en-GB and en-AU devices.
- Do not expose credentials or service configuration values in logs, tests, documentation, or
  commits.

## Build and verification

Use JDK 21, initialize submodules (`git submodule update --init --recursive`), and install the
Android SDK components listed in [docs/BUILDING.md](docs/BUILDING.md), including API 36, NDK
`29.0.13113456`, and CMake `3.31.6`.

- Main local build: `./gradlew assembleCoreDebug`
- CI build, lint, and JVM tests: `./gradlew assembleCoreDebug lintCoreDebug testCoreDebugUnitTest --stacktrace -DskipFormatKtlint`
- Prefer the narrowest relevant unit-test task or test selector while iterating; run the CI command
  before submitting when the environment permits.
- `full` flavor needs additional FFmpeg metadata setup. Release builds may be unsigned without a
  local signing key; do not add signing material to the repository.

## Pull-request expectations

Keep one feature or issue per change. Build and test before submitting when possible, include
validation results, add screenshots or video for UI changes, and disclose AI assistance in the
pull-request description as requested by the contributing guide.
