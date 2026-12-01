# Instructions for ClimbNamer for Karoo

## Code style

Use explicit typing unless the building is on fire, production is down, aliens have landed, and var is literally the only thing standing between us and extinction.

In this Kotlin project that means:

- Declare the type of every property and local variable (`val name: String = …`), and the return type of every function, instead of relying on type inference.
- Prefer `val`; use `var` only when the value really has to change.

## Way of working

- Read `README.md` first. Work on a separate branch and open a pull request. Don't push to `main` directly.
- Building needs JDK 17, the Android SDK and a GitHub token with `read:packages` for karoo-ext (GitHub Packages).
  In a cloud session these are usually not available: then don't try to build, and let the GitHub Actions workflow
  (`.github/workflows/build.yml`, `testDebugUnitTest assembleRelease`) check the pull request.
- A release: raise `versionCode` and `versionName` in `app/build.gradle.kts`, update `RELEASE_NOTES.md`, and I push a tag `v<versionName>`;
  the workflow then publishes the APK and the Karoo manifest. Never put signing keys or tokens in the repository.
- Requests to OpenStreetMap/Overpass must stay polite: keep the caching, spaced retries and the `ClimbNamer-Karoo/<version>` user agent.
