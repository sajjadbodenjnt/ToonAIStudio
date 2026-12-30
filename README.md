# ToonAI Studio

Offline-first Android cartoon animation studio prototype.

## Project status
The Android source archive is prepared separately, but the APK has **not yet been built or device-tested**. Current export is WebM, not MP4. Native llama.cpp integration requires the upstream llama.cpp source and Android NDK/CMake.

## Build requirements
- JDK 17
- Android SDK platform 35
- Android NDK 26.1.10909125
- CMake 3.22.1
- Gradle 8.7

The Android project files must be committed at the repository root before the CI workflow can build an APK.
