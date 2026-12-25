# microDurability 26.4.1 Fabric port

Standalone self-contained port based on the supplied 26.2 compatibility implementation.

## Build
Requires JDK 25. Run `./gradlew --no-daemon build` (or `gradlew.bat` on Windows).

This is an initial port scaffold. The 26.2 HUD mixin/rendering method signatures must be
verified against Minecraft 26.4.1; a successful compilation does not replace in-game
testing. The build output is in `build/libs/`.
