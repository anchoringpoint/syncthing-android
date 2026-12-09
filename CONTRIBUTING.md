# Contributing

AI-assisted and autonomous AI contributions are welcome in this fork. Codex, Claude Code,
Cursor, and other tools can help write issues, propose changes, or review pull requests.

## Issues

Describe the behavior you observed or the feature you want. For bugs, include the app and
Android versions, steps to reproduce, and the expected and actual results. Remove private
information from logs and screenshots.

## Pull requests

Keep the diff focused, readable, and free of unrelated formatting changes. Build and test your
change from a checkout with the Syncthing submodule, JDK 21, the Android SDK and NDK, and the Go
version in `gradle/libs.versions.toml`.

```sh
./gradlew testDebugUnitTest assembleDebug
```

The same Gradle checks run in CI. Contributions are distributed under the license applicable to
the files they change. See [LICENSE](LICENSE) for the project's main license.

## Releases

Pushing a `v*` tag runs the build and publishes a signed APK when the checks pass. The
repository's Actions secrets provide the signing key. Other builds use a local debug key.
Use the signed Downloads under [Releases](https://github.com/anchoringpoint/syncthing-android/releases)
for updates that can be installed over a previous release of this fork.
