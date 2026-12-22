# PvP

PvP lives in two dedicated arenas, away from survival, so fights never destroy anyone's base.

## Arenas

| Arena | Style | Size |
|---|---|---|
| **Mace** | Hilly natural terrain | About 140x140 |
| **Crystal** | Flat natural terrain | About 120x120 |

- There is **one Mace world and one Crystal world**, shared by everyone.
- Terrain is natural (grass, dirt, stone, deepslate, a few caves) with **no ores, spawners or structures** and a real world border.
- **No mobs** can spawn there, not even with commands.
- Blocks can be placed and broken, but **nothing drops** and blocks mined in the arena are removed from your inventory when you leave.
- Both arenas **reset every hour**. A boss bar counts down to the reset, and announcements go out before it happens. Everyone is sent back to the spawn when it resets.
- Movement and teleport commands (home, tpa, rtp, kit, ...) are blocked inside the arenas. Leave with `/spawn` or `/pvp leave`.

## Rules

- Each arena bans the weapons of the other one (for example, no mace in the Crystal arena) and TNT is not allowed.
- You fight with **your own kit**.
- A **combat tag** stops players from escaping fights by teleporting or logging out.

## Bounties

- `/bounty` opens a menu where you put a price on a player's head.
- The bounty is paid to whoever defeats the target.
- A kill feed announces fights.

## `/rtpq`: random teleport queue

Players can queue with `/rtpq`. The server announces who is looking for a partner, with a clickable button. When two players are matched, a short countdown runs and **both arrive at the same random spot** in the survival world, ready to team up or fight.

## Testing

The arenas were tested with scripted bots in a sandbox server: generation, spawn on grass, world border, no mobs, block cleanup on exit and hourly reset.
