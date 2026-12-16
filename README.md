# ECHOBOUND: THE LIVING WORLD
## Full Foundation — Minecraft Java Edition

## ***Table of contents***
 **[INSTALLATION](#installation)**
 **- [FIRST-TIME PLAY](#first-time-play)**
 **- [WORLD MEMORY AND STAGES](#world-memory-and-stages)**
 **- [AUTOMATIC BIOME DISCOVERIES](#automatic-biome-discoveries)**
 **- [AMBIENT WORLD EVENTS](#ambient-world-events)**
 **- [LIVING NATURE](#living-nature)**
 **- [QUEST: THE FIRST ECHO](#quest-the-first-echo)**
 **- [ARTIFACTS](#artifacts)**
 **- [ECHO CREATURES](#echo-creatures)**
 **- [ANCIENT BOSS: GUARDIAN OF FORGOTTEN TIME](#ancient-boss-guardian-of-forgotten-time)**
 **- [VILLAGE MEMORIES](#village-memories)**
 **- [FORGOTTEN CIVILIZATION AND MEMORY ARCHIVE](#forgotten-civilization-and-memory-archive)**
 **- [FORGOTTEN REALM](#forgotten-realm)**
 **- [PLAYER INTERFACE](#player-interface)**
 **- [ADMIN AND TEST COMMANDS](#admin-and-test-commands)**
 **- [MULTIPLAYER](#multiplayer)**
 **- [TROUBLESHOOTING](#troubleshooting)**

**———————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————**

ECHOBOUND turns exploration into a persistent progression adventure. The world records biome discoveries, responds with ambient events, rewards exploration, and unlocks increasingly powerful stages, artifacts, quests, and encounters.

**———————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————————**

## INSTALLATION

1. Download the ZIP.
2. Open your Minecraft installation's `saves` folder.
3. Open the folder for the world where you want ECHOBOUND.
4. Open or create `datapacks`.
5. Place the ZIP file directly inside `datapacks`.
6. Load the world and run `/reload`.
7. Run `/datapack list enabled` and confirm ECHOBOUND is enabled.
8. Run `/function echobound:interface/help`.


## FIRST-TIME PLAY

1. Run `/function echobound:core/start`.
2. Explore different biomes. ECHOBOUND detects first-time visits to its supported biome list automatically.
3. Each new biome grants 5 Memory and increments Discoveries.
4. Use `/function echobound:interface/status` to view progress.
5. Start the opening quest with `/function echobound:quests/start`.
6. Earn Memory to unlock the five world stages.


## WORLD MEMORY AND STAGES

| Stage      | Memory required  |                What happens?                 |
|------------|-----------------:|----------------------------------------------|
| Dormant    | 0–49             | The world is quiet; exploration begins.      |
| Awakening  | 50               | First awakening title, particles, and sound. |
| Resonance  | 150              | A stronger world response is unlocked.       |
| Revelation | 300              | The ancient presence notices the player.     |
| Rebirth    | 500              | Final foundation progression milestone.      |

Memory is stored per player and persists with the world. It is not reset by `/reload`.


## AUTOMATIC BIOME DISCOVERIES

First-time visits to the following biome IDs are tracked independently for each player:

Plains, Sunflower Plains, Forest, Flower Forest, Birch Forest, Old Growth Birch Forest, Dark Forest, Taiga, Snowy Taiga, Old Growth Pine Taiga, Old Growth Spruce Taiga, Savanna, Savanna Plateau, Windswept Savanna, Desert, Badlands, Wooded Badlands, Eroded Badlands, Jungle, Sparse Jungle, Bamboo Jungle, Swamp, Mangrove Swamp, Snowy Plains, Ice Spikes, Snowy Slopes, Grove, Meadow, Frozen Peaks, Jagged Peaks, Stony Peaks, River, Frozen River, Beach, Snowy Beach, Stony Shore, Ocean, Deep Ocean, Cold Ocean, Deep Cold Ocean, Lukewarm Ocean, Deep Lukewarm Ocean, Warm Ocean, Deep Frozen Ocean, Mushroom Fields, Dripstone Caves, Lush Caves, Deep Dark, Nether Wastes, Crimson Forest, Warped Forest, Soul Sand Valley, Basalt Deltas, The End, End Highlands, End Midlands, Small End Islands, and End Barrens.

The first visit to each supported biome awards Memory once. The tracking objectives are per-player.


## AMBIENT WORLD EVENTS

Approximately once every 60 seconds of active game ticking, one ambient event is selected:
- Memory Whisper  — an amethyst chime and message.
- Resonance Wave  — enchantment particles and a message.
- Starlight       — end-rod particles and a message.
- Quiet           — a short atmospheric message.
- Omen            — cave ambience and a warning message.

The timer uses game ticks. It pauses while the world is not ticking.


## LIVING NATURE

Forest biomes periodically produce a restorative blessing:
- Short regeneration effect.
- Cherry-leaf particles.
- Cooldown to prevent constant activation.

Manual nature command:

    /function echobound:nature/recovery


## QUEST: THE FIRST ECHO

Start:

    /function echobound:quests/start

Objective: record three discoveries. The quest checks the player's Discoveries score and completes when it reaches three.

Reward:
- 30 Memory.
- One Memory Shard.
- Quest completion announcement.


## ARTIFACTS

Artifacts are vanilla items with custom names, lore, and `minecraft:custom_data` identifiers.

| Artifact                | Base item      | Identity       |
|-------------------------|----------------|----------------|
| Memory Shard            | Amethyst Shard | `memory_shard` |
| Echo Key                | Tripwire Hook  | `echo_key`     |
| Relic of the First Echo | Echo Shard     | `first_relic`  |

Give commands:
- `/function echobound:artifacts/give_shard`
- `/function echobound:artifacts/give_key`
- `/function echobound:artifacts/give_relic`

Crafting recipes:
- Memory Shard:  amethyst shards surrounding an Echo Shard.
- Echo Key:      iron ingots, an Echo Shard, and a tripwire hook.


## ECHO CREATURES

Summonable named encounters use vanilla entities with persistent tags:
- Memory Wisp   — Allay
- Echo Watcher  — Evoker

Commands:
- `/function echobound:creatures/summon_wisp`
- `/function echobound:creatures/summon_watcher`

These entities use vanilla AI and combat rules.


## ANCIENT BOSS: GUARDIAN OF FORGOTTEN TIME

Summon:

    /function echobound:bosses/summon_guardian

The Guardian uses a Ravager as its base entity and has three health-based phases:
1. Initial phase
2. Second phase:  speed and strength effects
3. Final phase:   stronger strength and resistance effects

Boss phase changes are monitored by the datapack tick controller while a tagged Guardian is near a player.


## VILLAGE MEMORIES

Record a village discovery:

    /function echobound:discoveries/village

This increments Discoveries, adds five Village Reputation, and awards Memory.

Add one reputation point:

    /function echobound:villages/reputation_up

View reputation:

    /function echobound:villages/reputation_status


## FORGOTTEN CIVILIZATION AND MEMORY ARCHIVE

Record a discovered structure:

    /function echobound:discoveries/structure

Unlock the first lore entry:

    /function echobound:archive/unlock_entry

The Archive entry reads:

"Before the world had a name, it had a memory."


## FORGOTTEN REALM

ECHOBOUND includes a custom dimension definition at `data/echobound/dimension/forgotten_realm.json`. It uses the vanilla Overworld noise generator and biome source as its initial terrain foundation.

Enter:

    /execute in echobound:forgotten_realm run tp @s 0 100 0

Or use the convenience function:

    /function echobound:dimensions/enter_realm

Return:

    /function echobound:dimensions/return

The realm is a separate dimension ID with vanilla Overworld terrain settings. Its own custom biomes, structures, and terrain palette can be added as an expansion without changing the dimension ID.


## PLAYER INTERFACE

- `/function echobound:interface/help`     — command guide
- `/function echobound:interface/status`   — Memory, stage, discoveries, reputation, and quest
- `/function echobound:core/start`         — begin the experience
- `/function echobound:core/reset_player`  — reset the executing player's ECHOBOUND scores

## ADMIN AND TEST COMMANDS

- `/function echobound:memory/award`               — +5 Memory
- `/function echobound:memory/award_small`         — +2 Memory
- `/function echobound:memory/award_large`         — +15 Memory
- `/function echobound:discoveries/biomes/plains`  — directly trigger the Plains discovery for testing
- `/function echobound:bosses/summon_guardian`     — summon the boss
- `/function echobound:archive/unlock_entry`       — unlock an Archive entry

Use these commands as a player, or execute them as a player with `/execute as <player> at <player> run function ...`.


## MULTIPLAYER

Memory, stage, discovery count, reputation, quest progress, cooldowns, and biome-visit flags are stored per player. Ambient world events are shared, while their messages and visual effects are delivered at each player's location.


## TROUBLESHOOTING

**The pack does not appear**
- Confirm `pack.mcmeta` is directly inside the ZIP file using Windows Explorer or TPS like 7-zip.
- Confirm the folder is inside the correct world's `datapacks` folder.
- Run `/reload` and `/datapack list available` or `/datapack list enabled`.

**A function is unknown**
- Check spelling and namespace: `echobound:function/path`.
- Check that the file is in `data/echobound/function/path.mcfunction`.
- Run `/reload` after changing files.

**I see duplicate scoreboard objective messages**
- Existing objectives are retained; these messages can appear on subsequent reloads. Do not delete objectives if you want to preserve progress.

**The realm does not load**
- Confirm the datapack is enabled and the dimension JSON is present at `data/echobound/dimension/forgotten_realm.json`.
- Run `/reload` and inspect the game log if the dimension registration fails.
- Use a backup before testing a new dimension in an established world.

Enjoy exploring. **The world remembers.**
