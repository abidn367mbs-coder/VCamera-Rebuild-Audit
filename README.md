# VCamera Rebuild Audit

Public, sanitized audit repository for the VCamera rebuild effort.

This repository intentionally contains **audit evidence and metadata only**. It does not contain the private repository's full source tree, APK, JAR files, native binaries, credentials, SDK caches, or research backups.

## Contents

- [Build and status report](build-status.md)
- [File inventory](file-list.md)
- [Gradle configuration](gradle-configuration.md)
- [Dependency notes](dependency-notes.md)
- [Rebuild changes](rebuild-changes.md)
- [License and provenance notes](license-notes.md)
- [Sanitized metadata snippets](snippets/)

## Important scope boundary

The debug build and unit-test task were verified in the private rebuild workspace. The original external `virtual.camera.camera:camera` camera hook/frame virtualization engine was not recovered, so this audit does not claim verified full virtual-camera runtime behavior.

Private implementation repository: [Manus2build](https://github.com/abidn367mbs-coder/Manus2build)
