# Build and status report

## Verified commands

The private rebuild workspace passed these commands:

```text
./gradlew :app:tasks --stacktrace --no-daemon
./gradlew :app:assembleDebug --stacktrace --no-daemon
./gradlew :app:testDebugUnitTest --stacktrace --no-daemon
```

Observed result: `BUILD SUCCESSFUL` for all three commands.

## APK metadata recorded from the private build

- Package: `virtual.camera.app`
- Version name: `1.0.0`
- Version code: `100`
- Compile SDK: `33`
- Minimum SDK: `24`
- Target SDK: `31`
- Debug APK SHA-256: `6f54919648cbbdaac4b89edad1a4183528b4d466268bba6846c525db8640b5bb`

The APK itself is intentionally not present in this public audit repository.

## What this proves

It proves that the repaired source/configuration in the private repository can configure, compile a debug APK, and run the available unit-test task in the stated environment.

It does not prove physical-device behavior, emulator behavior, Play approval, or full camera virtualization runtime behavior.
