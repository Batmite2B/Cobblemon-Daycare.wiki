

[Spanish?](https://github.com/Batmite2B/Cobblemon-Daycare/wiki/Gu%C3%ADa-en-espa%C3%B1ol)

## Find or craft a nursery

Look for a Nursery Terminal in Cobblemon Pokémon Centers, or craft one with 4 iron ingots, 2 redstone dust, 1 copper ingot, 1 smooth stone, and a Cobblemon Monitor. See [Incubation Nests](#incubation-nests) for the nest recipe.

![Nursery Terminal with its screen on](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/terminal-in-world.png)

![Nursery Terminal recipe in the 3 × 3 crafting grid](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/terminal-recipe.png)

## Your first hatchling

1. Move two [compatible Pokémon](#egg-groups-and-ditto) from your party into a habitat.
2. Press **Start**, then collect eggs from the egg slot. The left panel previews the offspring.
3. Put an egg in a nest. Right-click it to check the timer or collect the hatchling.

![Togepi in the offspring preview, two parents in the habitat, and one egg in the collection slot beside Stop](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/first-hatchling.png)

## Egg Groups and Ditto

Hover over a Pokémon in the terminal to see its Egg Groups. Pair a male and a female that share a group; the mother usually determines the species.

**Example:** Male Pikachu and female Eevee share Field.

![Pikachu and Eevee in the habitat, with Field shown in Eevee’s details](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/egg-group-pair.png)

Ditto can breed with an eligible Pokémon regardless of sex or Egg Group, but not with another Ditto. The offspring comes from the other Pokémon’s line. **Example:** Ditto and Pikachu produce Pichu.

![Ditto and Pikachu in the habitat with Pichu in the offspring preview](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/egg-group-ditto.png)

## Stats and inheritance

Each stat has an IV from 0 to 31. Higher IVs improve that stat.

- **Power Items** set a minimum for the matching stat based on the holder’s IV. Use the arrow on the left panel to see the offspring’s **Minimum IVs**.

  ![All six Power Items shown in inventory slots](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/power-items.png)

  *Left to right: Power Weight (HP), Power Bracer (Attack), Power Belt (Defense), Power Lens (Sp. Atk), Power Band (Sp. Def), Power Anklet (Speed).*

  **Example:** An Eevee with 12 HP IV holds a Power Weight, so its eggs can roll 12–31 HP IV. If one hatches with 24, the minimum stays at 12 until you use that hatchling as a parent and give it the Power Weight. Changing parents or items does not affect eggs you already have.

  Inherited minimum IVs pass from a hatchling to its own offspring, even when it no longer holds the matching Power Item. For example, you can set a Speed minimum in the next generation without losing the HP minimum you already secured.

  If the parents hold different Power Items, both stats get a minimum. If both parents hold the same Power Item, the higher minimum applies to that stat.

  ![Eevee holds a Power Weight, and the offspring preview shows 12 HP under Minimum IVs](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/power-weight-minimum-ivs.png)

- **Destiny Knot** increases parental IV inheritance from three stats to five.
- **Everstone** passes down the holder’s nature. If both parents hold one and their natures differ, either can pass down.

  ![Destiny Knot on the left and Everstone on the right](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/destiny-knot-everstone.png)

- **Egg Moves:** the terminal previews up to four eligible moves known by the parents.
- **Ability and Poké Ball** can pass down, but the preview does not guarantee an ability.

## Masuda Method

Breed compatible Pokémon with different original player trainers (OTs) to increase the chance of a shiny offspring. Both parents must have a known player OT. The terminal displays the boosted shiny odds beneath the breeding status. By default, the method gives six shiny rolls: approximately **1 in 683** instead of 1 in 4096. A shiny parent alone does not guarantee a shiny offspring.

## Mirror Herb

Give a Mirror Herb to the Pokémon that will learn the move, and place it with a Pokémon that already knows an eligible Egg Move. The recipient must have an empty active move slot. Press **Teach** in the terminal to learn one eligible move at a time. The Pokémon do not need to be compatible for breeding, and the Mirror Herb is not consumed.

## Habitats and progress

You start with habitat I. Each unlocked habitat can run its own pair. Select a locked tab to see its price; see [Server configuration](#server-configuration) for the defaults and how to change them. A heart means breeding is active; an exclamation mark means the egg tray needs attention.

![Preview of the locked Ocean habitat showing an unlock price](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/locked-ocean-habitat.png)

## Incubation Nests

Put a hay bale in the center of the crafting grid and seven sticks around it, leaving the top-middle slot empty.

![Incubation Nest recipe with a hay bale in the center, seven sticks around it, and the top-middle slot empty](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/incubation-nest-recipe.png)

A nest holds up to four eggs by default. Eggs with higher IVs take longer. Nests need support underneath; use scaffolding to stack them. The base timer runs offline.

Right-click an incubating egg to check and activate any bonuses it qualifies for. They stack, but time spent unloaded does not earn bonus progress.

| Bonus | Requirement | Extra progress |
| --- | --- | ---: |
| Shelter | Roof and protection on at least three sides | 15% |
| Light | Block light of at least 10 above the nest | 15% |
| Caregiver | An eligible Pokémon out of its ball within 16 blocks | 30% |

**Caregivers:** Togepi, Exeggcute, Chansey, Blissey, Happiny, Vullaby, Togetic, Kangaskhan, Maushold, or a Pokémon with Flame Body. A player’s Pokémon counts; a wild one doesn’t.

**Shelter example:** a solid roof and fences on both sides and the back leave the front open.

![Open-front barn with roof and fences on three sides](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/66b7c98dc58aee35f64935625e1992b70595e517/docs/screenshots/nest-shelter-example.png)

[See the Shelter +15% bonus in game](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/66b7c98dc58aee35f64935625e1992b70595e517/docs/screenshots/nest-shelter-active.png).

![Incubation nests with eggs and a stacked scaffolding setup](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/stacked-incubation.png)

## Hopper automation

Place your terminal over a hopper, select an unlocked habitat and turn on its hopper toggle. Only the player who placed the terminal can do this, so village terminals can’t export eggs. A habitat can export through one terminal at a time.

Route eggs to storage or an Incubation Nest. If a nest already has eggs, the incoming eggs must have the same owner.

| Export off | Export on |
| --- | --- |
| ![Hopper with a red X](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/hopper-off.png) | ![Hopper with a green check mark](https://raw.githubusercontent.com/Batmite2B/Cobblemon-Daycare/main/docs/screenshots/hopper-on.png) |

## Server configuration

Edit `config/cobblemondaycare.json` on the server, or in your instance for singleplayer. Restart the server or reopen the world to apply changes.

| Setting | What it controls | Default |
| --- | --- | --- |
| Habitat unlocks | Payment item and prices for habitats II–IV | Relic Coins: 16 / 32 / 64 |
| `breeding` | Egg timer, storage per habitat, Ditto, shiny odds | 5 min, 8 eggs, Ditto on, 1 in 4096; 6 Masuda rolls |
| `incubation` | Time per 31 total IV points, minimum time, eggs per nest | 3 min, 1 min, 4 eggs |
| `bonuses` | Boosts, block light and eligible caregivers | [Incubation bonus table](#incubation-nests) |
| `automation` | Hopper export at the terminal and intake at the nest | Both allowed |

Set a habitat price to `0` to make it free. Habitats still unlock in order. Existing configs keep their configured prices. Set `breeding.masudaRolls` to 1 to disable the Masuda bonus (valid range: 1–64).

**Example:** charge emeralds and produce an egg every three minutes.

```json
{
  "habitatUnlockItem": "minecraft:emerald",
  "habitatUnlockCosts": { "yard2": 16, "yard3": 32, "yard4": 48 },
  "breeding": { "secondsPerEgg": 180 }
}
```

[Default config](https://github.com/Batmite2B/Cobblemon-Daycare/blob/main/docs/cobblemondaycare.example.json) · [Setting names and ranges](https://github.com/Batmite2B/Cobblemon-Daycare/blob/main/docs/habitat-unlock-costs.md)

If you find a bug or have an idea for an addon, [open an issue](https://github.com/Batmite2B/Cobblemon-Daycare/issues).
