# CrafterSMP: Minecraft Economy Server

**CrafterSMP** is an **economy** Minecraft server for about 50 players. Java and Bedrock players join the same server (crossplay), and everything is designed to stay lag-free.

![Spawn preview](apercu-spawn.png)

> This repository is a **showcase and documentation hub**. It explains what the server does and how it was built. The source code of the custom plugin is private.

## At a glance

| | |
|---|---|
| Game version | Minecraft **1.21.11** on **Paper**, Java 21 |
| Platforms | Java **and** Bedrock (crossplay) |
| Players | About 50 |
| Language | Everything players see is in English |
| Custom plugins | **EcoCore** (economy, menus, crates, PvP, teams, ranks, spawn) and **CrafterDJ** (music) |
| Status | Feature-complete in a test environment, going to live playtests (see [Status](#status)) |

## Documentation

| Document | What is inside |
|---|---|
| [Features](docs/FEATURES.md) | Everything players can do, with the main commands |
| [Economy](docs/ECONOMY.md) | How money, prices, the shop, selling, orders and gems work |
| [Ranks](docs/RANKS.md) | Staff and supporter ranks, tags, colors and perks |
| [PvP](docs/PVP.md) | Mace and Crystal arenas, bounties, combat rules |
| [CrafterDJ](docs/CRAFTERDJ.md) | The music DJ at spawn: how it works and its commands |
| [Technical overview](docs/TECHNICAL.md) | Stack, worlds, how the plugin is built and tested |
| [Changelog](docs/CHANGELOG.md) | Full history of the changes since the first version |

## Highlights

- **A full economy**: every obtainable item has a sell value, a `Worth` line on every item tooltip, a shop, an auction house and player buy orders.
- **Gems ◆**: a second currency earned by playing, spent on spawners and crate keys.
- **Crates** with a 3D wheel of fortune opening animation, virtual keys and a Key-All every hour.
- **PvP arenas** for Mace and Crystal fights, shared by everyone and reset every hour.
- **Teams, friends and bounties** for social play.
- **A floating cherry-blossom spawn** with NPCs that open the menus, a parkour with a leaderboard, an AFK world and two portals.
- **A music DJ** (CrafterDJ) that plays synchronized music for everyone nearby.
- **Voice chat** support through Simple Voice Chat (Java).

## Stack

| Role | Software |
|---|---|
| Server | Paper 1.21.11 |
| Crossplay | Geyser, Floodgate, ViaVersion, ViaBackwards |
| Permissions and base | LuckPerms, EssentialsX, Vault, PlaceholderAPI |
| Scoreboard and tab list | TAB |
| Voice | Simple Voice Chat |
| Packets | PacketEvents (used for the item `Worth` tooltip) |
| Performance | Chunky (map pre-generation), spark (profiling) |
| Custom | **EcoCore**, **CrafterDJ** (private code) |

## Community

The server has its own Discord with announcements, updates, a ticket system, support channels and a role for every rank. Rank colors and tags are listed in [Ranks](docs/RANKS.md).

## Status

- Everything described in this repository is implemented.
- Features are built and tested in a **sandbox server with scripted bots** (menus, crates, economy, PvP arenas, teams and more). Live playtests with real Java and Bedrock players are the next step.
- The **Bedrock connection** still has to be confirmed with a real Bedrock client.
- Next steps: playtest with Java and Bedrock players, choose a host, pre-generate the map, public launch.

## License

All rights reserved. See [LICENSE](LICENSE).
