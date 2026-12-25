# microDurability 26.x port workspace

Contains two isolated Fabric projects copied from the supplied 26.2 implementation:
- microdurability-26.3
- microdurability-26.4.1

Each project has its own Gradle wrapper/toolchain because the Fabric Loom/Gradle
requirements differ between the Minecraft releases. GitHub Actions builds both and
uploads JAR artifacts.

IMPORTANT: These are porting scaffolds, not verified working releases. HUD method
names and mixin targets still need compilation and in-game validation on each game
version. Do not install in a valuable world without a backup.
