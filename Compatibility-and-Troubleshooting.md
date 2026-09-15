# Compatibility and Troubleshooting

## Compatibility

- Minecraft Bedrock 1.26.30 or newer
- Both included packs active; joining players must accept the Resource Pack
- Standard graphics and Vibrant Visuals/PBR
- Single-player, multiplayer, Realms, and compatible Bedrock Dedicated Servers
- Overworld, Nether, and End
- No cheats, commands, Beta APIs, experimental toggles, or required dependencies
- Achievement compatible, verified in a cheats-off Survival world with no experiments
- Optional Andy's Salvage Table integration registers all 35 tool recipes at world load

The optional Salvage Table registration fails harmlessly when that add-on is absent. Third-party blocks are recognized only when they expose compatible vanilla-style tags; untagged custom blocks are skipped rather than guessed.

## Known limits

- Mining selections are capped at 125 blocks to protect server ticks.
- Previews are capped at 128 outlines per refresh.
- The Tiller works on one horizontal layer and does not terrace slopes.
- Sugar-cane channels are dug but never filled with free water.
- Personal pattern, crop, and Tiller choices are stored per player; global family availability is stored on the world.

## Troubleshooting

### The tool changes only one block

- Confirm the Behavior Pack is active and that family is enabled.
- Hammers and Excavators continue only through eligible blocks in the targeted material family.
- Ask an operator to run `scriptevent andys_excavators:list` if the cause is unclear.

### No outline appears when I hold a tool

- Stop crouching; previews hide while a menu gesture is being made.
- Confirm the Resource Pack is active and accepted on a server or Realm.
- Aim at a valid target for the held family.

### The tool sprite is missing

- Activate or re-accept the Resource Pack, then completely leave and reopen the world.

### The Scythe will not break farmland

- This is deliberate. Scythes cannot break farmland so a fast crop swing cannot carry through the plant and damage the field.

### The Tiller made a hole in the center

- That is the irrigation cell. Fill it manually or enable Auto water fill while carrying a supported fill block and filled Water Bucket.

### Auto water fill or the lamppost does nothing

- Open the Tiller menu and inspect the live availability labels.
- Water fill needs Mangrove Roots or stairs plus a filled Water Bucket.
- The lamppost needs a fence and supported light, a successful water fill, and two clear blocks above the center.

### Sugar Cane will not grow

- Flood every dug channel and plant only on the growing rows beside water.
- Sugar Cane does not grow on farmland or dirt paths.

### Pumpkins or melons are not producing

- Keep the green fruit rows empty. Stems need a neighboring open block for fruit.

### The Seeder Rake plants fewer than 16 crops

- The Rake silently skips occupied or invalid cells and stops when the selected item runs out.
- Check crop-specific support, adjacent water for Sugar Cane, and all four open sides for Cactus.

### A disabled tool does nothing

- Disabled families are intentionally silent. An operator can re-enable the family through pack settings, the operator menu, or `scriptevent andys_excavators:set <tool> on`.

### Drops disappeared

- Drops use Minecraft's standard five-minute item lifetime. Large area jobs create many items at once, so collect them as you work.

### A command says “Denied”

- Only operators and the Bedrock Dedicated Server console may read or change global tool settings through scriptevents.

## Reporting problems

Include:

- Advanced Hammers, Excavators & More version
- Exact Minecraft Bedrock version and platform
- Standard or Vibrant Visuals graphics
- Single-player, multiplayer, Realm, or server
- Active Behavior and Resource Pack order
- Tool family, material tier, pattern, orientation, and relevant Tiller/Seeder choice
- Exact reproduction steps and visible result
- Screenshots or video
- Relevant Content Log entries
- Whether the issue repeats in a new backed-up test world with other add-ons disabled
