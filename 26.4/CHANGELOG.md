# 0.4.0-beta.2 - Minecraft 26.4 (Fabric)

- Migrate all existing server feature sources into an independent Minecraft 26.4 project: player statistics, activity snapshots and trends, advancement rankings, player exclusions, pigeon and street wanderer leaderboards, shared waypoints and categories, performance analysis, QQ reporting, piglin optimization and Beta update installation.
- Adapt commands to Minecraft 26.4's permission levels and serializable argument types.
- Build with Java 25, Gradle 9.8.0, Fabric Loader 0.20.1 and Fabric API 0.169.3+26.4. Fabric API is required on the server.
- Pass the dedicated-server profiler and piglin barter regressions, plus the offline social leaderboard regression using 1000 synthetic players. Existing exclusions, waypoint category, social calculation and update installer checks also pass.
- Preserve the Minecraft 26.2 and 26.3 source trees and build environments.

This is a **Fabric-only Beta release for Minecraft 26.4**, requiring Java 25.
NeoForge source is staged but its Minecraft 26.4 dependency, build and runtime have
not been verified; no NeoForge binary is included. Client UI/protocol
interoperability and live QQ delivery remain unverified. Existing 26.3 artifacts
remain available in previous releases.
