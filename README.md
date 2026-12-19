# Minecraft Economy Server

An **economy** Minecraft server for about 50 players, supporting **Java and Bedrock** (crossplay) and designed to stay lag-free.

![Spawn preview](apercu-spawn.png)

> This repository is a **showcase**: it presents the project. The code of the custom plugin is private.

## Overview

- Minecraft **1.21.11** on **Paper**, Java 21
- Java **and** Bedrock players on the same server
- Goal: no lag (pre-generated world, reduced view distance)
- A custom plugin, **EcoCore**, replacing several paid or heavy plugins

## What players get

- **Shop** (`/shop`), **sell** (`/sell`) and **auction house** (`/ah`)
- **Player orders** (`/orders`)
- **Stars ✦** earned by playing, spent on spawners and keys
- **Crates** with different rarities
- **Podium leaderboards**: playtime, money, kills, deaths, stars
- An airy **spawn** with NPCs that open the menus
- **Claims**, **homes**, **RTP**, ranks

## Plugins used

| Role | Plugins |
|---|---|
| Crossplay | Geyser, Floodgate, ViaVersion, ViaBackwards |
| Base | LuckPerms, EssentialsX, Vault, PlaceholderAPI |
| Claims | GriefPrevention |
| Performance | Chunky, spark |
| Custom | **EcoCore** (private code) |

## Status

Being tested locally. Next steps: choose a host, test with a Bedrock player, pre-generate the map.

## License

All rights reserved. See [LICENSE](LICENSE).
