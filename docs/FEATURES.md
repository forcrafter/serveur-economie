# Features

Everything players can do on CrafterSMP. All menus and messages are in English and work the same for Java and Bedrock players.

## Spawn

- A **floating cherry-blossom island** with a golden compass rose, a three-tier fountain and a floating server title.
- **NPCs** that open the main menus (shop, auction house, orders, leaderboards, ranks, crates, Discord link, server guide) and look at the player as they walk by.
- **Double jump** to fly around the spawn.
- **Parkour** between small islands, with checkpoints, a live timer and a **top 10 leaderboard** of the best times. `/leave` takes you back to the spawn.
- **Two portals**: the Survival Portal (random teleport into the survival world) and the PvP Arena portal.
- **Crates** with an aura of particles, placed close to the arrival point.
- The spawn can be **updated without being rebuilt**: when the design changes, the plugin applies only the difference at the next start.

## Economy

See [Economy](ECONOMY.md) for how it works.

- `/shop`: buy items from a clean category menu (End, Nether, PvP, Food, Redstone).
- `/sell`: sell the item in your hand or everything in your inventory. Shulker boxes sell their contents and you keep the box.
- `/value`: browse the sell value of every obtainable item, A to Z, with search and sorting.
- `/ah`: the auction house, with search and sorting.
- `/orders`: post a buy order (item, quantity, price per piece) so other players can fill it.
- `/bal` and `/baltop`: your balance and the richest players.
- A **Worth** line on every item tooltip in the inventory.
- **Gems ◆**: a second currency (`/gems`, `/gemshop`, `/gempay`).

## Crates and keys

- Crates: **Common, Rare, Epic, Legendary** and the **Gem Crate**.
- Rare, Epic and Legendary crates open with a **3D wheel of fortune** in front of the player. Common crates and Bedrock players use a menu roulette.
- **Virtual keys**: keys are stored on your account, with a floating `You have N Keys!` hologram.
- **Key-All**: every hour everyone online receives a key.
- **Gem Crate**: you *pick* your reward among powerful, time-limited tools:
  - a 3x3 pickaxe,
  - an axe that fells a whole tree,
  - an axe that **sells the contents of chests** you break (the chest stays in place).

## Spawners

- Natural spawners are removed. Spawners are **virtual and stackable**: they keep their own storage, produce the drops of their mob on a timer, and can be sold from the menu.
- They are mined with **Silk Touch** and are never sellable.
- Bought with gems from the Gem Shop.

## PvP

See [PvP](PVP.md).

- Shared **Mace** and **Crystal** arenas, reset every hour.
- **Bounties**, a kill feed and a combat tag.
- **`/rtpq`**: queue up and get teleported to the same random spot as another player.

## Social

- **Teams**: a 6-line menu with members, invites (with accept/deny buttons), team home, team chat (`/tc`) and a friendly-fire toggle.
- **Friends**: per-friend options (private messages, `/tpa`, `/tpahere`, auto-teleport).
- **Teleport requests** (`/tpa`, `/tpahere`, `/tpaccept`, ...) with clickable buttons and a short cooldown.
- **Homes**: a bed-menu with rename, delete and teleport actions. The number of homes depends on your rank.
- **`/ignore`**, private messages and a **chat protection** system (anti-spam, anti-advertising, bad-word filter).
- **`/report`** to flag a player to the staff.
- **Simple Voice Chat** support for Java players.

## Daily life

- `/daily`: a 7-day streak calendar that resets every Monday.
- `/kit`: kits by rank, claimable every 24 hours.
- `/afk`: a dedicated flat AFK world where players earn gems while they are away.
- **Leaderboards** as podiums at the spawn and in a menu: playtime, money, kills, deaths, gems, blocks placed, blocks broken.
- **`/settings`**: toggles for night vision, auto-accept teleport requests, message sounds, who can message or teleport to you, and more.
- **Scoreboard** and **tab list** with live stats, ping and a key-all countdown.

## Music

A **DJ** at the spawn plays music for everyone nearby. See [CrafterDJ](CRAFTERDJ.md).

## Server management

- A dedicated **staff mode** with a clear set of moderation tools, split by rank (see [Ranks](RANKS.md)).
- **Maintenance mode**, scheduled and announced **restarts**, a world border, and an auto-generated command list.
- **Discord** integration through links in game (`/discord`, `/store`, `/vote`), and `/guide` for the world border sizes.
