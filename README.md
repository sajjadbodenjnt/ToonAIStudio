# ToonAI Studio

An Android WebView-based cartoon scene studio prototype.

## Included in this build
- Bengali story prompt and offline template-based three-scene outline.
- Animated 2D canvas preview with Mina, Raju, Jinn and Pori.
- Play/pause and scene switching.
- Canvas recording via Web MediaRecorder.
- Android MediaStore save bridge to Downloads/ToonAIStudio (WebM).

## Important limitations
This is **not yet a full AI cartoon generator**. It does not include llama.cpp inference, a Bengali TTS model, trained character animation, or MP4/H.264 encoding. Scene outlines use local templates. The current video export is WebM, not MP4.

## Build
GitHub Actions workflow builds a debug APK with JDK 17, Android SDK 35 and Gradle 8.7. Open Actions and download the `ToonAIStudio-debug-apk` artifact after a successful run.
