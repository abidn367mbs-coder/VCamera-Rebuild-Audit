# File and module inventory

## Private implementation repository modules

| Path/module | Public audit status | Role |
|---|---|---|
| `app/` | Metadata only | Android application UI, app-management flow, settings UI |
| `opensdk/` | Metadata only | Recovered `com.hack.opensdk` library module |
| `camera/` | Metadata only | Local `MultiPreferences` settings compatibility module |
| `stateview/` | Metadata only | Vendored StateView UI module |
| `floatingview/` | Metadata only | Minimal FloatingMagnetView UI module |
| `app/libs/catloadinglibrary-1.0.9.aar` | Not included | Binary UI dependency kept private |
| `gradle/wrapper/` | Metadata only | Gradle wrapper files kept in private repository |
| `VCamera-rebuild-status.md` | Reproduced in audit form | Private rebuild status documentation |

## Deliberately excluded

- Full Kotlin/Java/XML source
- `hack.jar`
- Native `.so` files
- APK/AAB outputs
- Gradle and Android SDK caches
- `local.properties`
- Credentials, tokens, signing keys, and private research backups
