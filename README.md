# Horizon Bedrock

A performance-first, Android-first Minecraft Bedrock-compatible client prototype written in Rust.

> **Current status:** this is an early independent voxel-engine prototype, not yet a full Minecraft Bedrock replacement. It does not currently import Bedrock worlds or connect to Bedrock servers.

## Build an Android APK with GitHub Actions

The repository includes a workflow at **Actions → Build Horizon Bedrock Android APK**.

1. Upload `Horizon-Bedrock-v0.3.0.zip` from the project source bundle to the repository root. Keep the filename exactly as written.
2. Open the **Actions** tab and select **Build Horizon Bedrock Android APK**.
3. Choose **Run workflow**. Leave **enable_vulkan** off for the default OpenGL ES build. Turn it on only to compile the optional Vulkan backend too.
4. When the run finishes successfully, open the run and download the artifact named **Horizon-Bedrock-0.3.0-Android-ARM64-APK**.

The workflow builds an ARM64 Android **debug APK** with GitHub's hosted Android SDK/NDK and Rust toolchain. The debug APK is signed with the standard debug key and is intended for testing, not Play Store distribution.

The workflow is configured to start automatically when the source ZIP is pushed to the `main` branch. It can also be started manually from the Actions tab.

## Renderer options

- OpenGL ES is the default Android renderer feature.
- Vulkan is optional and can be selected in the workflow input.
- Enabling Vulkan does not disable OpenGL ES.

## Local build requirements

See [docs/BUILDING.md](Horizon-Bedrock/docs/BUILDING.md) for the source archive's build notes. The Android workflow uses Java 17, Android platform/build tools 35, NDK 27.1.12297006, Rust stable with `aarch64-linux-android`, cargo-ndk, and Gradle 8.7.

## Important limitations

The current prototype is not a complete Bedrock client. Bedrock world import, Bedrock network/RakNet compatibility, Microsoft/Xbox authentication, full gameplay systems, and release signing remain future work. Performance goals such as 3× FPS are targets, not verified results.
