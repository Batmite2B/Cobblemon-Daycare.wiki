# Player Guide

CobbleNursery adds Pokémon breeding and egg incubation to Cobblemon. It is made for **Minecraft 1.21.1**, **Fabric**, and **Cobblemon 1.8.x**.

[Guía en español](https://github.com/Batmite2B/CobbleNursery/wiki/Gu%C3%ADa-en-espa%C3%B1ol)

## Find or craft a nursery

The Nursery Terminal is where you assign parents and collect eggs. Craft one with four iron ingots, two redstone dust, one copper ingot, one smooth stone and a Cobblemon Monitor. You may also find terminals in some Cobblemon Pokémon Centers. For the nest recipe, see [Incubation Nests](#incubation-nests).

![Nursery Terminal with its screen on](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/terminal-in-world.png)

![Nursery Terminal recipe in the 3 × 3 crafting grid](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/terminal-recipe.png)

## Your first hatchling

1. Open the Nursery Terminal and move two compatible Pokémon from your party into the habitat. Usually, you need a male and a female that share an Egg Group. The mother usually determines the offspring’s species.
2. Select **Start**. The panel shows the expected offspring and any eligible Egg Moves. Click the egg slot to collect eggs as they appear.
3. Place an egg in an Incubation Nest. Right-click the egg to check its time remaining or collect the hatchling when it’s ready.

![Togepi in the offspring preview, two parents in the habitat, and one egg in the collection slot beside Stop](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/first-hatchling.png)

## Egg Groups and Ditto

Select or hover over a Pokémon in the terminal to see its Egg Group or Groups in the left panel. Look for at least one shared group when choosing parents. Ditto can breed with an eligible Pokémon regardless of sex or Egg Group. The offspring comes from the other Pokémon’s evolutionary line. Two Ditto cannot breed with each other.

**Example:** A male Pikachu and a female Eevee share the Field Egg Group.

![Pikachu and Eevee in the habitat, with Field shown in Eevee’s details](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/egg-group-pair.png)

**Ditto example:** The same male Pikachu can breed with Ditto. The terminal shows Pichu as the offspring.

![Ditto and Pikachu in the habitat with Pichu in the offspring preview](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/egg-group-ditto.png)

## Stats and inheritance

An individual value (IV) is a number from 0 to 31 that a Pokémon receives at birth for each stat. Higher IVs improve their corresponding stats. A minimum IV is the lowest value the offspring can get for that stat.

- **Power Items:** There are six, one per stat. The equipped parent’s IV is the minimum for that stat. Use the arrow on the terminal’s left panel to see the offspring’s **Minimum IVs**.

  ![All six Power Items shown in inventory slots](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/power-items.png)

  *Left to right: Power Weight (HP), Power Bracer (Attack), Power Belt (Defense), Power Lens (Sp. Atk), Power Band (Sp. Def), and Power Anklet (Speed).*

  **Example:** An Eevee with 12 HP IV holds a Power Weight. Its eggs can roll 12–31 HP IV. If one rolls 24, that hatchling keeps its 24, but the same pair’s next egg still has a minimum of 12. To raise the minimum to 24, hatch that egg, use the hatchling as a parent, and give it the Power Weight.

  ![Eevee holds a Power Weight, and the offspring preview shows 12 HP under Minimum IVs](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/power-weight-minimum-ivs.png)

  The minimum depends on the current pair and their items. It is not saved per player or carried over to another pair. Swapping parents or removing the item only affects future eggs.

- **Destiny Knot:** Increases the number of stats eligible for parental IV inheritance from three to five. It does not make those IVs perfect.
- **Everstone:** If just one parent holds an Everstone, the offspring inherits that parent’s nature. When both hold one and their natures differ, either nature can be inherited.

  ![Destiny Knot on the left and Everstone on the right](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/destiny-knot-everstone.png)

  *Destiny Knot (left) and Everstone (right).*

- **Egg Moves:** The offspring can inherit compatible Egg Moves known by its parents. The terminal can display up to four.
- **Ability and Poké Ball:** These can be inherited, but the exact outcome depends on the parents. The terminal does not guarantee a particular ability.

## Habitats and progress

The first habitat is unlocked by default. The terminal has four habitat tabs, and each unlocked habitat can run its own pair. Select a locked tab to see its price. Servers can change the prices and payment item in [Server configuration](#server-configuration). The terminal’s heart indicates active breeding; the exclamation mark indicates that the egg tray needs attention.

Habitats 2, 3, and 4 cost **64, 128, and 192 Relic Coins** by default. No extra economy mod is needed.

![Preview of the locked Ocean habitat at its default price of 64 Relic Coins](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/locked-ocean-habitat.png)

## Incubation Nests

To craft an Incubation Nest, place **one hay bale** in the center of the crafting grid and **seven sticks** around it. Leave the top-middle slot empty.

![Incubation Nest recipe with a hay bale in the center, seven sticks around it, and the top-middle slot empty](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/incubation-nest-recipe.png)

A nest holds up to four eggs. Incubation advances while you are offline, and eggs with higher IVs generally take longer. Put the nest on a supporting block. Scaffolding lets you stack nests vertically.

Right-click an egg to see the active incubation bonuses:

| Bonus | Condition | Extra progress |
| --- | --- | ---: |
| Shelter | The nest has a roof above it and protection on at least three sides | 15% |
| Light | Block light above the nest is at least 10 | 15% |
| Caregiver | An eligible Pokémon is within 16 blocks | 30% |

Caregivers include Togepi, Exeggcute, Chansey, Blissey, Happiny, Vullaby, Togetic, Kangaskhan, Maushold, and Pokémon with Flame Body. These bonuses can stack. The base timer still runs offline, but time spent unloaded does not receive retroactive bonus progress.

**Shelter example:** Build a small barn with a solid roof and fences along both sides and the back. Leave the front open. A roof alone does not count. Right-click an egg to verify the Shelter bonus.

![Open-front barn with roof and fences on three sides](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/66b7c98dc58aee35f64935625e1992b70595e517/docs/screenshots/nest-shelter-example.png)

[See the Shelter +15% bonus in game](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/66b7c98dc58aee35f64935625e1992b70595e517/docs/screenshots/nest-shelter-active.png).

![Incubation nests with eggs and a stacked scaffolding setup](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/stacked-incubation.png)

## Hopper automation

1. Place your own Nursery Terminal above a hopper.
2. Open the terminal, select an unlocked habitat, and turn on its hopper toggle. Export starts disabled. Only the person who placed the terminal can configure its export.
3. Route the hopper into storage or into an Incubation Nest. An Incubation Nest can accept matching-owner eggs when it already has eggs inside. To hatch an egg, still interact with it yourself.

Each habitat exports through at most one terminal at a time. A village terminal can still be used for breeding, but it cannot be configured for hopper export.

| Export off | Export on |
| --- | --- |
| ![Hopper with a red X](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/hopper-off.png) | ![Hopper with a green check mark](https://raw.githubusercontent.com/Batmite2B/CobbleNursery/main/docs/screenshots/hopper-on.png) |

## Server configuration

Edit `config/cobblenursery.json` on the server, or in your Minecraft instance for singleplayer. Restart the server or reopen the world. Players joining a server do not need to copy its config. CobbleNursery creates the file if it does not exist and never rewrites it. Missing fields use their defaults; invalid values fall back and log a warning. The generated file uses short `//` comments, which the mod accepts.

| Section | What you can change | Defaults |
| --- | --- | --- |
| Habitat unlocks | Payment item and prices for habitats II–IV | `cobblemon:relic_coin`, 64 / 128 / 192 |
| `breeding` | Time per egg, storage per habitat, Ditto, and shiny odds | 300 seconds, 8 eggs, Ditto allowed, 1 in 4096 |
| `incubation` | Time per 31 total IV points, minimum time, and nest capacity | 180 seconds, at least 60 seconds, 4 eggs |
| `bonuses` | Shelter, light and caregiver percentages; required light; caregiver range, species and abilities | 15% / 15% / 30%, block light 10, range 16 blocks, and the [default caregiver list](#incubation-nests) |
| `automation` | Toggle terminal export and nest intake independently | Both allowed; export still needs to be enabled for each habitat in the terminal |

Use a registered item ID for `habitatUnlockItem`. A price of 0 makes that habitat free without skipping the unlock order. Lowering storage limits does not remove existing eggs or unlocks. A bonus percentage of 0 disables that bonus.

**Example:** use emeralds to unlock habitats and produce one egg every three minutes. Any omitted settings keep their defaults.

```json
{
  "habitatUnlockItem": "minecraft:emerald",
  "habitatUnlockCosts": { "yard2": 16, "yard3": 32, "yard4": 48 },
  "breeding": { "secondsPerEgg": 180 }
}
```

[All setting names and ranges](https://github.com/Batmite2B/CobbleNursery/blob/main/docs/habitat-unlock-costs.md) · [Full default file](https://github.com/Batmite2B/CobbleNursery/blob/main/docs/cobblenursery.example.json)

If you find a bug or have an idea for an addon, [open an issue](https://github.com/Batmite2B/CobbleNursery/issues).
