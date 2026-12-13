# AbsServerTool for Minecraft 26.4

This independent project contains the server statistics, snapshots and activity
metrics, player exclusions, advancement leaderboards, entertainment leaderboards,
performance profiler, shared waypoints and categories, QQ reports, piglin
optimization and staged update installer from the 26.3 source tree.

Build with Java 25 and the included Gradle 9.8.0 wrapper:

```powershell
.\gradlew.bat -PfabricOnly build
.\gradlew.bat -PfabricOnly :fabric:runProfilerRegression :fabric:runPiglinRegression
.\gradlew.bat -PfabricOnly :fabric:runSocialServerRegression
```

The Fabric toolchain uses Loom 1.19.7, Loader 0.20.1 and Fabric API 0.169.3+26.4.
The protocol remains version 2. Social observation fingerprints use 26.4, so
observations spanning a game-version change begin a new observation period.

NeoForge source is staged in `26.4NeoForge`. Its dependency version is deliberately
unset pending verification of an officially published 26.4 artifact. Once a real
artifact is available, pass `-Pneo_version=<published-version>` to include and
build the NeoForge module. NeoForge compilation and runtime acceptance remain
pending, and the staged source is not a verified NeoForge release.

The permission checks use `CommandPermissionLevels`, introduced by the 26.4 command
refactor. Piglin regression commands run through the real server command entry
point instead of the removed `Commands.getDispatcher()` API.

All command parameters use the 26.4 serializable argument implementations in
`net.minecraft.commands.arguments`. The Fabric build uses Loom's dedicated-server
Minecraft JAR configuration.

Artifacts are written under `26.4Fabric/build/libs` and, after NeoForge is enabled,
`26.4NeoForge/build/libs`.

The previous 26.2 and 26.3 projects remain unchanged. This directory has its own
wrapper, dependencies, sources and runtime directories and does not include those
projects in its build.

Validation on 2026-12-13:

| Area | Result |
| --- | --- |
| Fabric production build | Passed on Minecraft 26.4 and Java 25 |
| Player exclusions | Existing verification passed |
| Social leaderboard calculation | Existing 42 assertions passed |
| Social server integration | Dedicated server regression passed: 1000 offline players, persisted observation windows, asynchronous query, absent/flash/wanderer board results |
| Waypoint categories | Existing verification passed |
| Beta update selection and deferred installation | Existing verification passed, including helper-process backup and replacement |
| Performance analysis | Dedicated server regression passed: retiring ticker, null sample, automatic report, repeated session |
| Piglin optimization | Dedicated server regression passed: permissions, threshold, isolated piglin, gold pickup, vanilla barter loot, immediate disable, persisted settings |
| Production archive | All feature packages present; no regression or verification classes packaged |

`runSocialServerRegression` checks 1000 synthetic offline-player records,
persisted observation windows, asynchronous queries and three board results.
It is separate from `runSocialRegression`, which requires two real modded clients.
Client UI/protocol interoperability, live QQ delivery and NeoForge runtime have
not been accepted as part of these server-only checks.

The Fabric binary is `absservertool-fabric-0.4.0-beta.3+26.4.jar`.
