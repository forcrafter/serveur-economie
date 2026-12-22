# Economy

The economy is built around a simple idea: **the harder or rarer an item is to obtain, the more it is worth**, and the shop always costs more than selling pays. Money is earned by working for it.

> This page explains the *design*. The full price list is intentionally not published.

## Principles

- **Every obtainable item has a sell value.** If you can get it in survival, `/sell` will pay for it.
- **Buying costs more than selling.** The shop price is always a multiple of the sell value, so buying and re-selling never makes money.
- **Specific items are priced exactly.** Enchanted books are priced by enchantment and level, and potions, splash potions, lingering potions and tipped arrows are priced by effect.
- **Spawners are not sellable**, and neither are the special tools won from the Gem Crate.
- **The price is visible everywhere.** Every item shows its `Worth` in its tooltip, `/value` lists every item, and the auction house and orders menus show the value next to each listing.

## Ways to earn money

| Source | How it works |
|---|---|
| Selling | Farm, mine, fish, hunt, then use `/sell` |
| Spawners | Stack spawners and sell their drops from the spawner menu |
| Player orders | Fill other players' buy orders (`/orders`) |
| Auction house | Sell items to other players (`/ah`) |
| Bounties | Collect the bounty on a player you defeat |
| Daily rewards | `/daily` streak |

## Ways to spend money

| Sink | How it works |
|---|---|
| Shop | Gear, nether and end items, food and redstone parts (`/shop`) |
| Orders | Post a buy order for the items you need |
| Auction house | Buy from other players |
| Bounties | Put a price on a player's head |
| Ranks | Supporter ranks are bought in the server store (see [Ranks](RANKS.md)) |

## Gems ◆

Gems are a second, slower currency, earned by **playing** rather than trading.

- Earned over time, and faster in the AFK world.
- Spent in the **Gem Shop** on stackable spawners and crate keys.
- Can be sent to a friend with `/gempay`.

## Why the economy works this way

- **No infinite loops.** Crafting never pays more than the ingredients are worth, and buying never pays more than selling.
- **Player-to-player trade matters.** Orders and the auction house give a reason to specialise (farmer, miner, trader).
- **Progression is visible.** Leaderboards for money, gems, playtime and more make progress something players can compare.

## Price source and tuning

Prices were first generated from item recipes and obtain methods, then replaced by a community price guide for Minecraft 1.21 (sell prices from the guide, shop prices derived from them). Prices live in plain configuration files and can be changed and reloaded in game without a restart, which makes balancing quick after launch.
