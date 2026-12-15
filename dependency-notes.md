# Dependency notes

## Recovered or locally integrated

- `opensdk`: recovered from public `DemonLee0719/VCamera` fork commit `7ef2732dafed813861b26f475d9ffeb6bad1f13a`; the module exposes the `HackApi` and `HackApplication` APIs used by the visible app.
- StateView: public source from `https://github.com/nukc/StateView`, integrated as a local module with required AndroidX UI dependencies.
- FloatingView: public source from `https://github.com/leotyndale/EnFloatingView`, reduced to the `FloatingMagnetView` API used by the visible app.
- CatLoadingView: version `1.0.9` AAR was reachable from a public artifact mirror and kept in the private repository.
- `MultiPreferences`: local clean-room settings-persistence compatibility implementation for the methods actually referenced by the visible app.

## Unresolved original dependency

Original declaration:

```gradle
implementation 'virtual.camera.camera:camera:1.0.0'
```

A public repository path configured by the original project did not expose the expected artifact metadata. The private rebuild therefore replaces only the visible settings API with a local compatibility module.

## Functional boundary

The local compatibility module does not implement camera interception, frame replacement, hook installation, or virtual-camera rendering. Those capabilities remain unverified and are not represented as complete in this audit.
