# Admin and Operator Guide

This page is for world owners, server operators, and anyone running Andy's Advanced Hammers, Excavators & More on a multiplayer world, Realm, or Bedrock Dedicated Server. Every category of behavior can be disabled if it conflicts with the world's rules or progression.

## In-game operator menu

The Behavior Pack gear screen provides the baseline global values. An in-world operator can also crouch-use a Hammer or Excavator and use the **Operator overrides** section beneath the personal pattern controls, or run:

```text
/scriptevent andys_excavators:admin
```

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/andys-advanced-hammers-excavators-and-more/main/images/operator-overrides.png" alt="Andy's Advanced Hammers, Excavators & More operator overrides" width="600">
</p>

### Enable Hammers

**What it controls:** All Hammer area mining.

**Why and when to change it:** Turn it off where rapid hard-block excavation conflicts with server progression or protected-building rules.

**Suggested starting value:** On.

### Enable Excavators

**What it controls:** All Excavator area digging.

**Why and when to change it:** Turn it off where bulk terrain reshaping is prohibited.

**Suggested starting value:** On.

### Enable Tillers

**What it controls:** All 9×9 Tiller layouts and their optional irrigation placement.

**Why and when to change it:** Turn it off where large farm preparation or automatic block placement is restricted.

**Suggested starting value:** On.

### Enable Scythes

**What it controls:** The 9×9 vegetation sweep and 3×3 mature-crop harvest.

**Why and when to change it:** Turn it off in protected gardens or where harvesting must remain one block at a time.

**Suggested starting value:** On.

### Enable Seeder Rakes

**What it controls:** Inventory-funded 4×4 planting.

**Why and when to change it:** Turn it off when batch planting is outside the server's intended progression.

**Suggested starting value:** On.

### Reset overrides to Behavior Pack gear settings

**What it controls:** Removes saved world overrides and reloads the five baseline values selected on the Behavior Pack gear screen.

**Why and when to change it:** Use it after changing pack settings or when an inherited world override is no longer wanted.

**Suggested starting value:** Leave off during normal saves; enable it once when intentionally resetting.

Disabled tools fail closed: they do not break blocks, prepare plots, harvest, or plant, and ordinary player use remains silent.

## Dedicated Server / console support

Every global setting is available without a form. Console/server-issued events are authorized by source; in-game command use remains operator-gated.

```text
scriptevent andys_excavators:set <hammer|excavator|tiller|scythe|seeder> <on|off>
scriptevent andys_excavators:get <tool>
scriptevent andys_excavators:list
scriptevent andys_excavators:status
scriptevent andys_excavators:reset
scriptevent andys_excavators:help
```

| Action | Effect |
| --- | --- |
| `set <tool> <on\|off>` | Changes one family and saves the world override. |
| `get <tool>` | Reports one family's current state. |
| `list` | Reports all five families and identifies overrides. |
| `status` | Reports how many families are enabled. |
| `reset` | Restores every Behavior Pack gear value. |
| `help` | Prints the command reference. |

`set` accepts singular or plural family names and common Boolean values including `on`, `off`, `true`, `false`, `yes`, `no`, `1`, `0`, `enable`, and `disable`. Both `scythe` and the internal compatibility name `sickle` are accepted.

**Suggested base configuration for a new server:**

```text
scriptevent andys_excavators:reset
scriptevent andys_excavators:list
```

## Fail-closed behavior

If authorization fails, no global setting changes. If a family is off, all of that family's world-changing actions are blocked. Personal menus remain available so player choices are not lost while an operator temporarily disables a family.

## Companion add-on integration

When Andy's Salvage Table is active, this add-on registers all 35 recipes at world load. If the Salvage Table is absent, no listener receives the registration and these tools continue normally; no hard dependency or administrator action is required.
