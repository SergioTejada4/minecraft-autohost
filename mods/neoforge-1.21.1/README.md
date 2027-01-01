# AutoHost P2P for NeoForge 1.21.1

Client mod for Minecraft 1.21.1 with NeoForge. It works with the shared AutoHost daemon in [`../../daemon`](../../daemon), which runs on a Raspberry Pi or Linux system.

Install and usage instructions are in the [repository README](../../README.md#neoforge-1211).

## Build

Requires Java 21 and Gradle.

```sh
cd mods/neoforge-1.21.1
gradle build
```

The client JAR is generated at `build/libs/autohost-client-0.1.0.jar`. The first Gradle build may take several minutes while Minecraft sources and mappings are prepared.
