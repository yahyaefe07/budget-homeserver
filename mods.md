# 🧩 Server Mod Configuration

This document tracks and details the specific Fabric mod stack deployed on the server. Because this environment runs on a legacy processor, the mods have been carefully selected and categorized to prioritize performance optimization, cross-play compatibility, and streamlined administration.

---

## 🚀 Performance & Core Optimization
These mods are responsible for reducing RAM usage, optimizing CPU thread utilization, and maintaining a stable 20 TPS.

* **`lithium-fabric`** — Optimizes physics, chunk loading, and entity AI to drastically reduce CPU overhead.
* **`ferritecore`** — Reduces the memory footprint of the server, allowing the game to run comfortably within its allocated 6GB container.
* **`c2me-fabric`** (Chunk Performance) — Uses multiple CPU cores to parallelize chunk generation and loading, reducing lag when players explore.
* **`krypton`** — Optimizes the network stack and entity data packet processing to lower network latency.
* **`Chunky-Fabric`** — Pre-generates world chunks while the server is empty, eliminating heavy chunk-generation lag during active gameplay.

---

## 🌐 Cross-Play & Network Connectivity
Enabling seamless connection features for diverse client types.

* **`geyser-fabric`** — A middleware proxy that allows Bedrock Edition players (Mobile, Console, Windows 10) to join this Java Edition server.
* **`Floodgate-Fabric`** — Removes the requirement for Bedrock players to own a Java account, allowing seamless linking.
* **`ViaFabric` & `ViaBackwards`** — Allows clients running older or newer versions of Minecraft to connect to the server without compatibility issues.

---

## 🛠️ Server Management & Administration
Essential backend tools used to secure and manage the server environment.

* **`LuckPerms-Fabric`** — An advanced permissions system used to manage player ranks, admin permissions, and command access.
* **`easyauth`** — Provides secure, database-driven user registration and login commands inside the game to handle offline-mode security safely.
* **`skinrestorer`** — Restores custom player skins for players connecting in offline mode.
* **`essential_commands`** — Adds staple hosting utilities like `/home`, `/warp`, and `/tpa` without needing a heavy server wrapper.
* **`NoChatReports`** — Strips cryptographic signatures from chat messages to keep the server's communications independent.

---

## 🎮 Gameplay & Utilities
Quality-of-life additions for active players.

* **`voicechat-fabric`** — Enables proximity voice chat directly within the game world.
* **`veinminer-fabric`** — Allows players to mine entire veins of blocks at once for faster resource gathering.
* **`claimguard-mod` / `teams-mod`** — Protects player builds from griefing by allowing land claiming.
* **`effortlessbuilding`** — Mirroring and advanced building tools to streamline large creative survival projects.
* **`economycraft-fabric` & `trade`** — Introduces an in-game currency system and secure player-to-player trading menus.
