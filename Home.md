# Yet Another Town

A Fabric client mod for organizing shared builds and maintenance through Xaero's World Map.

**Current version: v1.0.0d (prerelease).** [Download](https://github.com/afterSuperSam/YetAnotherTown/releases/tag/v1.0.0d) · [Release notes](https://github.com/afterSuperSam/YetAnotherTown/blob/main/CHANGELOG.md)

## Features

- Register projects on the map, view owners and status, and resize project areas with conflict details.
- Search and filter projects, save local favorites and navigate with temporary waypoints.
- Report maintenance issues and complete outstanding repairs.
- Manage members, world history and up to three pinned common facilities per world.
- English and Simplified Chinese, with responsive pages and resource-pack-aware buttons.

## Requirements

One JAR supports **Minecraft 26.1.2, 26.2 and 26.3** with **Java 25+** and Fabric. **Mod Menu** is optional.

Fabric Loader 0.19.3+ is declared; automated checks use **0.19.5**. Install Fabric API, Xaero's World Map and Xaero's Minimap for your Minecraft version.

| Minecraft | Oldest checked Fabric API | Oldest checked World Map | Oldest checked Minimap |
| --- | --- | --- | --- |
| 26.3 | 0.160.5+26.3 | 1.46.2 | 26.5.1 |
| 26.2 | 0.152.1+26.2 | 1.41.0 | 26.1.0 |
| 26.1.2 | 0.145.4+26.1.2 | 1.40.14 | 25.3.10 |

These are individual version baselines, not a guarantee that any combination works. **World Map 1.47.1 and Minimap 26.6.1 must be updated together**; older versions also have pairing restrictions. See the [exact checked versions and compatibility coverage](https://github.com/afterSuperSam/YetAnotherTown#install).

## Get started

New installations connect to the public town service at `https://server.moesam.com`; existing custom addresses are preserved. Press **K** while connected to your Minecraft server to create or join a town. Open **M** to browse projects; right-click an area to navigate. Tap **X** for project details or hold it to stop navigation.

The Minecraft game server does not need the mod. Project records sync through the town service; terrain maps remain local.

## Town service hosting

The `server/` directory is temporarily excluded from the current repository and release. Self-hosting files for v1.0.0d are currently unavailable. Use the public service or a compatible service supplied by your administrator.

See [Server Deployment](Server-Deployment) for hosting status and guidance for existing installations. The [README](https://github.com/afterSuperSam/YetAnotherTown#readme) contains the full player guide.
