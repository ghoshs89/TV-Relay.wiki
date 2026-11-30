# Build and release

Use JDK 17, the Android SDK required by the project, and the checked-in Gradle wrapper. This wiki documents the application code shipped in the **v1.0.182** tag.

## Local verification

```bash
./gradlew :app:testReleaseUnitTest :app:lintRelease :app:compileDebugAndroidTestKotlin
```

Use the synthetic provider for instrumentation or troubleshooting that requires a predictable catalog and media stream. See the checked-in screenshot and device-check scripts for the emulator setup. [Synthetic provider](https://github.com/ghoshs89/TV-Relay/tree/v1.0.182/tools/fake-provider) · [Workflow](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/.github/workflows/build.yml)

## Release checks

1. The build job runs release unit tests and lint, assembles the APK, then verifies its signing certificate and records its SHA-256.
2. The device job checks playback, profiles, the guide, and an in-place upgrade from an earlier signed APK. Screenshots are captured on TV and phone when requested. Requested screenshot jobs must pass before the workflow publishes.
3. The publish job verifies that the transferred APK bytes and certificate match the build. It attaches the APK to a release. The signing key is available to the signing job only.
4. When **Also run the benchmark** is ticked on `workflow_dispatch`, `tools/bench/bench.sh` records frame times per screen, playback stall and buffer-cap counts, and three within-run `dumpsys meminfo` snapshots (`after-playback`, `after-movies`, `end`) for build-to-build comparison.
5. Verify the release’s tag, version code, signed APK, and distribution channel. A beta uses GitHub’s prerelease flag and appears to devices that opted into beta updates.

The 1.0.182 release verified an upgrade from 1.0.178 that preserved profiles, parental approvals, favourites, viewing history, resume position, and settings. [Release CI](https://github.com/ghoshs89/TV-Relay/actions/runs/46293927927)
