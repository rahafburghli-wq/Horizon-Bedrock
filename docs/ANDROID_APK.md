# Android APK build

The Android ARM64 test APK is built by GitHub Actions.

1. Open the Actions tab.
2. Select **Build Horizon Bedrock Android APK**.
3. Choose **Run workflow** and leave optional Vulkan disabled for the default GLES build.
4. Download the **Horizon-Bedrock-0.3.0-Android-ARM64-APK** artifact from a successful run.

The workflow uses a debug signing key. It is for local testing, not Play Store distribution.
