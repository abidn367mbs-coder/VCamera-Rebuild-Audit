# Rebuild changes

1. Restored a complete Gradle wrapper.
2. Added the missing `opensdk` module and its source/resources from a public fork.
3. Added a local `camera` module for the visible `MultiPreferences` settings contract.
4. Added local StateView and FloatingView modules for unresolved UI coordinates.
5. Added the CatLoading 1.0.9 AAR to the private repository.
6. Upgraded AGP/Kotlin/Gradle compatibility for JDK 21 execution.
7. Added AGP 8 namespace, BuildConfig, AndroidX, and final-resource compatibility settings.
8. Initialized `MultiPreferences` from the application class.
9. Fixed the local video copy loop to write only the valid byte count: `fos.write(buffer, 0, len)`.
10. Preserved the original target SDK and broad manifest permissions as known follow-up risks rather than silently changing application behavior.

## Verification status

Build and unit-test task passed in the private workspace. No physical device or emulator runtime test was performed in the sandbox.
