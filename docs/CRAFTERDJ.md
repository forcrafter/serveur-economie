# CrafterDJ

**CrafterDJ** is a music plugin for Paper that adds a **DJ** NPC at the spawn. Players open a menu, pick a song, and everyone near the DJ hears it at the same time.

## What it does

- **A menu** with a music library, search, categories, a "now playing" view and song info.
- **Synchronized playback** for every player within a radius of the DJ.
- **An approved library**: only songs the admins have added can be played, so the music always fits the server.
- **Fair use protections**: a cooldown per player, a confirmation before replacing a song that is playing, and a minimum delay between two changes.
- **Suggestions**: players can suggest a song, which goes to a moderation queue and can notify the staff on Discord. A suggested link is informational only.
- **Volume control** for staff (0 to 200%).

## Music sources

The plugin never downloads or extracts audio from streaming services. It supports two modes:

1. **Vanilla music discs (default).** The library uses the 23 music discs from the game itself. Nothing is redistributed and no resource pack is needed.
2. **Custom music.** Admins can add their own tracks (their own creations, CC0 or properly credited CC-BY music) through a resource pack. Every track records its license.

## Commands

The main command is `/dj` (aliases `/crafterdj`, `/music`).

| Who | Command | Effect |
|---|---|---|
| Everyone | `/dj` | Open the DJ menu |
| Everyone | `/dj search <text>` | Find a song by title or artist |
| Everyone | `/dj now` | Show what is playing |
| Everyone | `/dj suggest` | Suggest a song |
| Helper+ | `/dj play`, `pause`, `resume`, `skip`, `stop`, `volume` | Control playback |
| Mod+ | `/dj reload`, `/dj library ...`, `/dj suggestions ...` | Manage the library and review suggestions |
| Co-Owner / Owner | `/dj setlocation`, `/dj npc respawn`, `/dj debug` | Place the DJ and inspect its state |

## Permissions

| Permission | Level | Includes |
|---|---|---|
| `crafterdj.use` | Everyone | Menu, search, choose, suggest |
| `crafterdj.control` | Helper | Playback control and volume |
| `crafterdj.manage` | Moderator | Library and suggestions |
| `crafterdj.admin` | Co-Owner / Owner | DJ placement and debug |

These are assigned to the matching ranks automatically by the server's rank setup.

## Status

- Installed on the test server.
- Tested in the sandbox: the plugin loads, the 23-disc library is playable, and `/dj`, `/dj search`, `/dj setlocation`, `/dj play` and `/dj now` work.
- Placing the DJ at its final spot in the spawn is done in game with `/dj setlocation`.
