# RTLauncher

RTLauncher is a native Rust-based Android client for **Minecraft: Java Edition 26.3**.<br>
The project focuses on running Java Edition on Android with native gameplay execution, Vulkan rendering, and support for existing Minecraft modifications and customization.

Built on the Horizon engine and Starling Android port, RTLauncher brings together native Rust code and Android-specific functionality. Gameplay runs directly as native machine code, without requiring a Java runtime to remain active. A temporary Java 25 runtime is used during the initial setup to prepare game assets.

The launcher supports **Iris and OptiFine shader packs**, along with a native Android touch HUD, customizable controls, and external gamepad input. Its control editor allows players to configure their touchscreen layout according to their preferences.

RTLauncher supports Android 8.0 (API 26) and newer, with builds targeting `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `x86`. Approximately 1.5–2 GB of available storage is recommended for installation and initial setup.

**The project uses components from the open-source community**:

- **Horizon**: Original engine by Ludovic Marie and contributors, licensed under MIT.
- **Starling**: Android port by JuanLuci, Vasysik, and contributors, licensed under PolyForm Shield with Starling Additional Terms 1.0.
- **RTLauncher**: Modifications and original implementation by [Ankit Mehta](https://github.com/realstarexx).

License information and applicable third-party terms are available in the project's `LICENSE` file.

**RTLauncher is an independent project.** <br>
> It is not an official Minecraft product and is not approved by, affiliated with, or associated with Mojang Studios or Microsoft. It contains no Minecraft source code, assets, or game data.
