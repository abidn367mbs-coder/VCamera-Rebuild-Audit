# Gradle configuration evidence

## Original baseline

- Android Gradle Plugin: `7.0.2`
- Kotlin Gradle plugin: `1.5.21`
- Gradle wrapper: missing in the audited checkout
- `compileSdkVersion`: `33`
- `targetSdkVersion`: `31`
- `minSdkVersion`: `24`
- Java/Kotlin target: JVM 1.8

## Repaired build configuration

- Gradle wrapper distribution: `gradle-8.2-bin.zip`
- Android Gradle Plugin: `8.1.0`
- Kotlin Gradle plugin: `1.8.22`
- Java runtime used for verification: JDK 21
- Android SDK used for verification: Platform 33 and Build Tools 33.0.1
- AndroidX enabled through `gradle.properties`
- Explicit module namespaces added for AGP 8 compatibility
- `buildFeatures.buildConfig true` enabled where recovered `opensdk` defines custom BuildConfig fields
- `android.nonFinalResIds=false` added for legacy Java `switch` statements over resource IDs

## Reproducibility note

A fresh checkout needs an Android SDK installation and a correctly configured `local.properties` or `ANDROID_HOME`/`ANDROID_SDK_ROOT`. Machine-specific SDK paths are not committed.
