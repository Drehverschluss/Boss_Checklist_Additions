# Changelog

## 0.3.2

NeoForge 1.21.1 · requires Boss Checklist 5.3.2 to 5.4.x · client & server

**Boss Checklist 5.4 support**

- Works with Boss Checklist 5.4.x. Boss Checklist 5.3.2 and newer 5.3.x versions keep working.
- Nothing changes in the addon itself: real stats, Pack Info tab, simulated drops and tiers work the same with both versions.
- Boss Checklist 5.4.0 now keeps every boss whose entity is registered by itself, so bosses whose entity namespace is not their mod id (for example Remnant Bosses with "remnants:*") show up without help, and entries whose entity does not exist are removed by Boss Checklist.
- The addon's namespace fix and the client option "hideMissingEntities" therefore only have an effect with Boss Checklist 5.3.x. With 5.4.x they are simply not needed.

## 0.3.1

NeoForge 1.21.1 · requires Boss Checklist 5.3.x · client & server

**Boss tiers**

- Packs can now give each boss a difficulty tier ("tier" in the pack file, a whole number from 1 upwards). The addon does not know what a pack's tiers mean or how many there are - that grouping is entirely up to the pack, just like location and base values.
- The tier is shown at the top of the Pack Info tab, appended to the "Lvl 120 · Solo" tooltip of the boss info screen, and in a tooltip when hovering a boss in Boss Checklist's own list.
- Hovering a shortened boss name in that list also shows its full name, even for a boss without a tier.
- By default a tier is named "Tier <n>" and colored automatically (green for the lowest tier, through yellow, orange and red, to a fixed violet for the highest tier). Packs can override both the name and the color per tier with language keys ("boss_checklist_additions.tier.<n>" and "boss_checklist_additions.tier.<n>.color").
- New client option "showTier" (default on) turns the tier display off everywhere.
- A boss without a "tier" field in its pack file is unaffected: no tier is shown, nothing else changes.
- Older servers without this addon, or without this update, still work: the client simply shows no tier.

## 0.2.1

NeoForge 1.21.1 · requires Boss Checklist 5.3.x · client & server

**Lag fix: drop simulation**

- Fixed heavy server lag while simulating drops when the world spawn was far from 0/0.
- The simulated boss and player are now placed together in a loaded chunk without structure references, near the world spawn or next to a player.
- Location-based loot modifiers such as Dungeon Difficulty now see open land, avoiding repeated biome and structure calculations in an unrelated unloaded chunk.
- The simulation waits while the server is overloaded and uses a time account, so it never adds more than a few milliseconds per tick on average.
- Slow trials are reported in the server log so expensive loot tables can be identified.
- The global minimum and maximum number of drop simulation trials can now be configured per world (defaults: 100-300).
- Cached drop results are automatically recalculated once because the simulation behavior changed.

Known limitation: the simulated chances remain an approximation from 100-300 solo kills without Looting. The simulated boss and player use the selected loaded, structure-free chunk as their location, which changes location-dependent item attributes but not which items drop.

## 0.2.0

NeoForge 1.21.1 · requires Boss Checklist 5.3.x · client & server

**New: real drops**

- The Drops tab of the boss book now shows the boss's real, simulated loot instead of Boss Checklist's static, hand-maintained list: every item with the chance it showed up in a solo kill without Looting (e.g. "73%" or "100% x2").
- Picks up loot added by datapacks, KubeJS and Global Loot Modifiers, and level-gated drops from Dynamic Difficulty (simulated across the boss's whole level range instead of never showing up).
- Drops a mod hands out from its own code instead of a loot table (e.g. the Wither's Nether Star) are kept from Boss Checklist's own list and marked with "?" instead of being lost.
- The tab updates itself live, without reopening it, once a boss's simulation finishes.
- No items are ever created in the world and the simulation uses its own random source, so the world's own randomness is never touched.
- Pack file field "loot_tables": points the simulation at the right loot table(s) for a boss that fills a reward chest on death instead of dropping items itself (e.g. Bosses of Mass Destruction's Obsidilith).
- New commands: /bcadditions drops (lists the simulated chances), /bcadditions drops refresh (discards saved results and simulates everything again).
- New client option replaceDrops (default on) and server option cacheDrops (default on, saves results so a modpack only pays the simulation cost once per change).

**Fixes and improvements**

- Fixed a server crash when a connected client does not have this addon (or still has an older, incompatible version): network packets are now only sent to clients that actually negotiated the channel.
- The time the simulation spends per server tick now adapts to how busy the server currently is, and automatically stops early once a boss's result has settled (100-300 trials instead of a fixed amount) — large modpacks finish simulating noticeably faster, without affecting the server's tick rate.

Known limitations: the simulated chances are an approximation (100-300 solo kills, no Looting), very rare drops can occasionally be missing, drops that depend on the player (e.g. Apotheosis gems) are simulated with a default player, and a boss with no loot table at all (only code-given drops) keeps Boss Checklist's original list unless a pack file's "loot_tables" points the simulation at the right table. See the README for the full list.

## 0.1.0

First release.

NeoForge 1.21.1 · requires Boss Checklist 5.3.x · client & server

**Features**

- Real boss stats: the Health/Armor tooltip in Boss Checklist shows the solo values with Dynamic Difficulty applied, with the base value next to them (e.g. "Health: 8550 (Base 450)"). Bosses with a level range show the full range.
- Pack Info tab: a green bookmark in the boss book opens a page with Strength (level, health, armor, attack) and Location (dimension, structure/biome, summoned or roams freely).
- Dungeon Difficulty support (optional): zone and loot level of the boss's home structure, zone bonuses included in the stats (random bonuses shown as their average, marked with ≈).
- Missing bosses: entries whose entity namespace differs from the mod id (e.g. Remnant Bosses) are no longer filtered out. Broken entries whose entity doesn't exist can be hidden.
- Correct base values for bosses that set their stats on spawn: taken from the pack file, from a real spawned boss, or from the entity itself.
- Pack files for modpack developers: data/<namespace>/boss_checklist_additions/bosses/<name>.json (datapack or KubeJS), see the README.
- Commands: /bcadditions dump, observed, forget <entity>, compare.
- Without the addon on the server, Boss Checklist stays unchanged.
