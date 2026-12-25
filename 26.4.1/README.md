# AbsServerTool for Minecraft 26.4.1

This independent project contains the server statistics, snapshots and activity
metrics, player exclusions, advancement leaderboards, entertainment leaderboards,
performance profiler, shared waypoints and categories, QQ reports, piglin
optimization and staged update installer from the 26.4 source tree.

Build with Java 25 and the included Gradle 9.8.0 wrapper:

```powershell
.\gradlew.bat -PfabricOnly build
.\gradlew.bat -PfabricOnly :fabric:runProfilerRegression :fabric:runPiglinRegression
.\gradlew.bat -PfabricOnly :fabric:runSocialServerRegression
```

The Fabric toolchain uses Loom 1.19.7, Loader 0.20.1 and Fabric API 0.170.1+26.4.1.
The protocol remains version 2. The 26.4 observation fingerprint
is retained so a patch upgrade preserves compatible leaderboard history. The
registry digest continues to detect changes in the tracked blocks and items.

The dual-loader build uses NeoForge 26.4.1.5-beta. Run the following from this directory.

```powershell
.\gradlew.bat build
.\gradlew.bat :neoforge:runPiglinRegression :neoforge:runSocialServerRegression
```

The permission checks use `CommandPermissionLevels`, introduced by the 26.4 command
refactor. Piglin regression commands run through the real server command entry
point instead of the removed `Commands.getDispatcher()` API.

All command parameters use the 26.4.1 serializable argument implementations in
`net.minecraft.commands.arguments`. The Fabric build uses Loom's dedicated-server
Minecraft JAR configuration.

Artifacts are written under `26.4.1Fabric/build/libs` and
`26.4.1NeoForge/build/libs`.

The previous 26.2, 26.3 and 26.4 projects remain unchanged. This directory has its own
wrapper, dependencies, sources and runtime directories and does not include those
projects in its build.
