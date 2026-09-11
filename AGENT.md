# AGENT.md

## 1. Executable Commands

- Dependency setup: Not configured as a separate install step; use the checked-in Gradle Wrapper.
- Development environment: `.\gradlew.bat --version`; use JDK 17, Android SDK Platform 35, and Build Tools 35.0.0.
- Local SDK configuration: create the ignored root `local.properties` with a valid `sdk.dir` when needed.
- Build debug APK: `.\gradlew.bat :app:assembleDebug`
- Build release APK: `.\gradlew.bat :app:assembleRelease`
- Install and run locally: `.\gradlew.bat :app:installDebug` on a connected device or emulator.
- Lint: `.\gradlew.bat :app:lintDebug` (Android Gradle Plugin lint; no autofix task is configured).
- Lint with autofix: Not configured; no lint autofix tool or task is present.
- Formatting: Not configured; no repository formatter is present.
- Full configured test suite: `.\gradlew.bat :app:testDebugUnitTest`
- Targeted test class: `.\gradlew.bat :app:testDebugUnitTest --tests "com.anomalyzed.docscanner.updater.ApkUpdateVerifierTest"`
- Targeted test method: `.\gradlew.bat :app:testDebugUnitTest --tests "com.anomalyzed.docscanner.updater.ApkUpdateVerifierTest.trustedDownloadUrlRequiresProjectGithubReleaseAsset"`
- Single-file validation: Not configured; use the targeted Gradle test selector for test files.
- Type checking: `.\gradlew.bat :app:compileDebugKotlin` (performed by the Kotlin compiler).
- Instrumentation tests: Not configured; no `app/src/androidTest` sources are present.
- CI Linux build: `chmod +x gradlew && ./gradlew assembleRelease && ./gradlew assembleDebug`.
- Release packaging: CI signs the release APK with `r0adkll/sign-android-release@v1` and uploads artifacts through GitHub Releases.

## 2. Operational Boundaries

### Always Do

- Inspect neighboring Kotlin, resource, manifest, and Gradle code before introducing a new pattern.
- Reuse the existing module, package, dependency-catalog, and build-variant conventions.
- For bugs, reproduce the issue with the smallest isolated test or verification first, then fix it.
- Run the narrowest relevant Gradle validation after each change; run the configured unit-test task before handoff.
- Keep the diff limited to files required by the task and preserve unrelated user changes.
- Preserve Android app-private storage behavior and `FileProvider` URI handling when changing document I/O or sharing.

### Ask First

- Adding, removing, or upgrading dependencies or changing `gradle/libs.versions.toml`.
- Changing public package contracts, manifest permissions/providers, persistent storage paths, or release metadata.
- Changing signing, updater trust checks, CI release behavior, or GitHub Actions permissions/secrets.
- Renaming or deleting shared components, resources, build variants, or generated/protected files.

### Never Do

- Never commit `local.properties`, `release.jks`, keystore material, credentials, tokens, or environment secrets.
- Never disable, delete, weaken, or bypass existing security tests or release verification to make validation pass.
- Never mass-format or refactor unrelated Kotlin, resource, Gradle, or documentation files.
- Never manually edit Gradle/build output or generated IDE/cache directories.

## 3. Repository-Specific Constraints

- Use the checked-in Gradle Wrapper (`gradlew`/`gradlew.bat`); do not introduce another package manager or build entry point.
- The app targets/compiles with SDK 35, supports API 24+, and requires JDK 17 for the documented setup and CI workflow.
- Debug uses application ID suffix `.debug`; release enables minification and must be signed by the configured CI secrets for distribution.
- Treat updater validation as a security boundary: accept only HTTPS assets from the project GitHub release path with a valid SHA-256 and matching signer.
- Scanned PDFs/images use app external-files directories with `context.filesDir` fallback and must be shared through the declared `FileProvider`.
- Keep generated outputs and local configuration out of commits: `build/`, `.gradle/`, `.kotlin/`, `.idea/`, `local.properties`, and `*.jks` are ignored/protected.
