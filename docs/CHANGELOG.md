# Changelog

How the server grew, from the first version to the current state. Dates are in December 2026. Versions are internal milestones of the **EcoCore** plugin.

## Latest

### Dec 23: Balance pass and new tools
- **Price rebalance**: sell values, shop prices and the enchant/potion price tables were adjusted again.
- **`/leave`**: leave the parkour and go back to the spawn.
- **`/sellaxe`**: staff can hand out the Sell Axe.
- **Market reset tool** for the owners, to wipe the auction house and orders (for example after a test phase).
- **Moderation**: staff can now record rule breaks and apply escalating bans, with a history of how many times a player was banned.
- Command list regenerated and checked.

### Dec 22: Fourteen-point pass
- **`/setspawn`** (owner): choose exactly where players arrive at the spawn. A full spawn rebuild never overwrites it.
- **Sell Axe** now leaves the chest in place and only sells what is inside.
- **`/sell` and shulker boxes**: an empty shulker sells for its own price. A full one sells its contents and you keep the box.
- **Shop**: inventory full no longer blocks a purchase; the rest drops on the ground. The *Gear* category became **PvP**, with new buy prices. A couple of prices were corrected so that buying and selling could never make a profit.
- **Crates**: Epic and Legendary rewards reworked.
- **Homes**: Crafter+ 12, Crafter++ 21, Crafter+++ and Owner 35.
- **`/guide`**: shows the size of the world borders. Two new NPCs: a **Discord** NPC with a clickable link and a **Guide** NPC.
- Smaller, cleaner welcome sign at the spawn.
- Anti-dupe checks re-verified, including a guard for teleporting on mounts with an inventory.

### Dec 21: Economy, DJ and polish
- **Economy update**: imported a community price guide for Minecraft 1.21 for every obtainable item. Exact prices for enchanted books and potions. The `Worth` tooltip and `/value` use the exact value.
- **CrafterDJ**: the music DJ plugin was added to the server.
- **Gem Crate** now offers three choices (3x3 pickaxe, tree-felling axe, chest-selling axe), each lasting 48 hours.
- **Promotions**: `/promote` and `/demote` now take a target rank, and a full clear resets a player to Member.
- Login message, AFK countdown, live parkour timer and double jump in the AFK world.
- Staff can take **and** put items in a player's inventory view.
- The spawn can now be **updated without rebuilding it**.

### Dec 21: Seventeen-point pass
- A new flat **AFK world** with gems for staying there.
- Parkour **top 10 leaderboard**.
- PvP: reset countdown boss bar, no drops from broken blocks, elytra allowed in both arenas.
- **Gems ◆** fully replace "stars" in everything players see.
- Scoreboard with symbols.
- Legendary Crate gets a Silk Touch pickaxe.
- Bounties allowed on yourself and on the Owner.

## December 20

- **Shared PvP arenas** (Mace and Crystal) with natural terrain, a world border and an hourly reset, replacing round walled maps.
- **New spawn portals**: PvP Arena and Survival.
- Bedrock connection setup updated for the latest Geyser.
- Bounties, `/pvp` menu, bad-word filter, maintenance mode, voice chat integration for staff.
- Teams: unlimited members, team bank removed. Friends: simplified.

## December 19

- **Worth tooltip** on every item through PacketEvents.
- **Crate fixes**: no more stuck crates after a disconnect.
- **Team menu** with banner, members, invite, leave, team chat and friendly fire.
- Staff ranks reorganised into Owner, Co-Owner, Developer, Sr. Mod, Mod, Sr. Helper and Helper with colored tags.
- Instant teleports, shorter cooldowns, redesigned homes menu.
- `/rank` menu, 30-day supporter ranks, Media rank with published requirements.
- The End is closed by default and opened by the owners.
- `/clear` with automatic backup and `/unclear`.
- **Discord server** created with channels, permissions, a ticket bot and a role for each rank.

## December 18

- Crates cleaned up: stray text, forbidden items and ender chest bugs.
- Star Crate reworked (pick your reward).
- Spawners: Silk Touch required, adoption of unregistered spawners.
- Homes menu, rank-based limits for homes, auction and orders.

## December 17

- **Economy overhaul**: a price for every obtainable item, with `/value` to browse them.
- **Shop** redone to match the design references (5 categories).
- **Gem Shop** redone with fixed prices from the design.
- `/settings` options: night vision, auto-accept teleport.
- **Orders**: one question at a time, then a confirmation menu.
- **Friends**, `/ignore`, `/kit`, `/ranks`, ender chest of 54 slots, rank-based donor perks.
- **Server named CrafterSMP**.
- Simple Voice Chat installed.
- New **PvP random teleport queue** (`/rtpq`) replaces duels.
- Chat protection, reports, staff chat, scheduled restarts, world border.
- A full pass over the original specification confirmed that every requested item was implemented.

## December 16

- **EcoCore v2**: the first version of the custom plugin, with a floating cherry-blossom spawn, NPCs, stackable virtual spawners, crates and a first set of leaderboards.
- Rank system and staff mode introduced, with the rule that **everything players see is in English**.
- Anti seed-cracking applied before generating the map.
- Visual polish: animated scoreboard, particle auras on crates, arrival effects, button sounds, a 3D wheel of fortune for the best crates.

## Before

- A first server prototype on Paper with crossplay (Geyser, Floodgate, ViaVersion, ViaBackwards), basic plugins (LuckPerms, EssentialsX, Vault, PlaceholderAPI) and performance tools (Chunky, spark).
- Third-party shop, auction and menu plugins were then replaced by the custom plugin.
