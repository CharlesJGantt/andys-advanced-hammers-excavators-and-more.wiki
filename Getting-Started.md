# Getting Started

## Requirements

| | |
|---|---|
| Minimum Bedrock version | 1.26.30 |
| Graphics | Standard graphics and Vibrant Visuals |
| Experimental toggles | None required |
| Cheats | Not required for any player-facing feature |
| Dependencies | None |
| Achievement compatible | Yes |

Both packs must be active. The Behavior Pack supplies all behaviour; the Resource Pack supplies the tool sprites and the selection outline. They are linked to each other, but it is worth verifying both.

## Installing

### Windows and desktop

1. Download `Andys_Advanced_Hammers_Excavators_And_More_0.1.28.mcaddon` from the official project page.
2. Open it with Minecraft Bedrock.
3. Wait for both **Andy's Advanced Hammers, Excavators & More [BP]** and **[RP]** to import.
4. Create a world, or edit an existing one.
5. Under **Behavior Packs → My Packs**, select the [BP] pack and choose **Activate**.
6. Confirm the [RP] pack is active under Resource Packs.
7. Enter the world.

### Android and iOS

Download the `.mcaddon`, then open or share it to Minecraft. Allow both packs to import, then activate both on the intended world. The exact sharing steps vary by device and OS version.

### Consoles

Consoles do not offer local `.mcaddon` import. Prepare the world on a Windows or mobile device with the add-on active, upload that world to a Realm, and join the Realm from the console. Minecraft delivers the world packs through its normal Realm process.

### Servers and Realms

Install and activate both packs on the world before uploading or starting it. Joining players must accept the Resource Pack or they will not see tool sprites or outlines. Test on a backed-up staging copy before deploying to an established shared world.

### Updating

1. Back up the world.
2. Import the newer `.mcaddon` and wait for both pack updates to complete.
3. Confirm the world is using the updated packs.

Your saved shape, crop, and Tiller settings are stored per player and survive updates. Tools already in chests and inventories keep working — the internal identifiers do not change between versions.

## Your first tool

Every family is crafted at a Crafting Table from a tier material and Sticks.

Each family has its own original shape, chosen so none of them collide with a vanilla Pickaxe, Shovel, Hoe, or Axe recipe. Empty cells must be left empty.

**Material** in the grids below means whichever tier you are making:

*   **Wooden** — any Planks: Oak, Spruce, Birch, Jungle, Acacia, Dark Oak, Mangrove, Cherry, Pale Oak, Bamboo, Crimson, or Warped
*   **Stone** — Cobblestone, Blackstone, or Cobbled Deepslate
*   **Copper** — Copper Ingot
*   **Golden** — Gold Ingot
*   **Iron** — Iron Ingot
*   **Diamond** — Diamond
*   **Netherite** — not crafted in a grid. Upgrade a finished Diamond tool at a **Smithing Table** with a Netherite Upgrade Smithing Template and a Netherite Ingot.

The Tiller, Scythe, and Seeder Rake shapes are not symmetric, so each of them also crafts mirrored if you prefer to build it the other way round.

### Hammer

| | | |
|:---:|:---:|:---:|
| Material | Material | Material |
| Material | Stick | Material |
| | Stick | |

*5 Material + 2 Sticks. Material: any Planks, Cobblestone, Copper Ingot, Gold Ingot, Iron Ingot, or Diamond.*

![The Diamond Hammer recipe: five diamonds and two sticks](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/recipe-hammer.png)

_The Hammer at Diamond tier._


### Excavator

| | | |
|:---:|:---:|:---:|
| Material | | Material |
| Material | Material | Material |
| | Stick | |

*5 Material + 1 Stick. Material: any Planks, Cobblestone, Copper Ingot, Gold Ingot, Iron Ingot, or Diamond.*

![The Diamond Excavator recipe: five diamonds and one stick](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/recipe-excavator.png)

_The Excavator at Diamond tier._


### Tiller

| | | |
|:---:|:---:|:---:|
| Material | Material | Material |
| Material | | Stick |
| | | Stick |

*4 Material + 2 Sticks. Material: any Planks, Cobblestone, Copper Ingot, Gold Ingot, Iron Ingot, or Diamond.*

![The Diamond Tiller recipe: four diamonds and two sticks](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/recipe-tiller.png)

_The Tiller at Diamond tier._


### Scythe

| | | |
|:---:|:---:|:---:|
| Material | Material | Material |
| | | Stick |
| | Stick | |

*3 Material + 2 Sticks. Material: any Planks, Cobblestone, Copper Ingot, Gold Ingot, Iron Ingot, or Diamond.*

![The Diamond Scythe recipe: three diamonds and two sticks](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/recipe-scythe.png)

_The Scythe at Diamond tier._


### Seeder Rake

| | | |
|:---:|:---:|:---:|
| | | Material |
| Stick | Stick | Material |
| | | Material |

*3 Material + 2 Sticks. Material: any Planks, Cobblestone, Copper Ingot, Gold Ingot, Iron Ingot, or Diamond.*

![The Diamond Seeder Rake recipe: three diamonds down the right column and two sticks](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/recipe-seeder-rake.png)

_The Seeder Rake at Diamond tier._


All thirty-five recipes appear in the Recipe Book and in five Creative inventory groups, one per family.


![Every tool family laid out across all seven material tiers](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/tool-lineup.png)

_All five families across all seven tiers — 35 tools._

## Controls

| Action | Hammer | Excavator | Tiller | Scythe | Seeder Rake |
|---|---|---|---|---|---|
| **Break a block** | Area mine | Area dig | — | Sweep or harvest | — |
| **Use on a block** | — | — | Prepare the plot | Sweep or harvest | Plant the 4×4 |
| **Crouch + use** | Shape menu | Shape menu | Tiller menu | — | Crop selector |

"Use" is right-click on desktop, the use button on a controller, or tap on touch.

Crouching also hides the preview outline, so a menu always opens with a clear view of the world.

![The shape menu with Pattern and Orientation dropdowns and a size slider](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/shape-menu.png)

_Crouch-using a Hammer or Excavator opens the shape menu._

## First configuration

Nothing needs configuring to start — every tool works immediately with sensible defaults.

- **Hammer and Excavator** default to a Cuboid 3 × 3 × 2 region that follows the face you hit. Crouch-use either one to change it.
- **Tiller** defaults to the Standard 9×9 field with both irrigation options off. Crouch-use it to pick a plot layout.
- **Seeder Rake** defaults to Wheat Seeds. Crouch-use it to choose a different crop.
- **Scythe** has no settings. It reads what you aim at and does the right thing.

Every one of these is saved per player, so each person on a server keeps their own.

## Reading the outline

Before any swing, the outline tells you what will happen:

| Colour | Meaning |
|---|---|
| **White** | Will be broken, or tilled to farmland. |
| **Blue** | Water: the Tiller's centre irrigation hole, and every dug sugar cane channel. |
| **Green** | Left open on purpose — the fruit rows of a pumpkin plot, the growing rows of a cane plot. |

If nothing outlines, that swing would change nothing — you are aiming at something the tool does not handle, or at ground that is already in the state the layout wants.

![A 9 by 9 grid of white outlines with a blue outlined block at the centre](https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/screenshots/preview-standard-field.png)

_A Tiller preview: eighty white cells become farmland, and the blue centre becomes the irrigation hole._

## Operator and console notes

Operators can turn each of the five tool families on or off for the whole world. See **[Features and Configuration](Features-and-Configuration)** for the operator menu and the full `scriptevent` command list. Ordinary players never need operator permission for anything.
