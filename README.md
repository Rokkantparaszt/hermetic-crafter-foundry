# Hermetic Crafter Import

A Foundry VTT module for the [arm5e](https://foundryvtt.com/packages/arm5e) system (Ars Magica 5th Edition). It imports a character that was shared online in [Hermetic Crafter](https://pewterrook.com/hermetic_crafter/info/) as a new actor.

This is an unofficial, fan-made tool.

## Install

In Foundry, go to **Add-on Modules**, select **Install Module**, and paste this address in **Manifest URL**:

```
https://github.com/Rokkantparaszt/hermetic-crafter-foundry/releases/latest/download/module.json
```

Then enable the module in a world that uses the arm5e system.

## Use

1. In Hermetic Crafter, open the character and select **Share online**. The app gives an ID.
2. In Foundry, open the **Actors** tab and select **Hermetic Crafter**.
3. Type the ID or the link, and select **Import**.

The module makes a new actor and shows a report. The report has three parts:

- Totals that are different in arm5e and in Hermetic Crafter: Characteristics, Size, Soak, Encumbrance, Abilities, Arts, spell levels and Mastery.
- Entries that are not in the arm5e compendia. They have the text of Hermetic Crafter.
- Data that arm5e has no place for.

The user must have the Foundry permission to create actors. In a macro: `game.modules.get("hermetic-crafter-import").api.importShared("412533")`.

## Requirements

- Foundry VTT 13.351 or later. Tested with 14.371.
- arm5e 3.0 or later. Tested with 3.0.1.23.
- arm5e Compendia (`arm5e-compendia`). Tested with 1.2.8.

## What the import does

- **Abilities, Virtues, Flaws, spells, weapons and armor** come from the arm5e compendia, with their pictures, descriptions and active effects. The numbers come from the character.
- **Puissant, Affinity and Deficient Art** are set up for the correct Ability or Art.
- **XP**: arm5e multiplies the XP for an Affinity, Hermetic Crafter stores the XP after that. The module stores the XP that gives the same score.
- **Modifiers** for Characteristics, Abilities, Arts and Soak become active effects of the actor. A toggle modifier can be switched on the Effects tab.
- **Weapon sets** go to the combat preparations of the actor.
- **The familiar** of a magus comes with the magus.

## Limits

- Each import makes a new actor. The module does not update an earlier import.
- The module does not import covenants. It writes only the name of the covenant.
- Magical effects of items are text in the item description.
- arm5e 3.0.1.23 shows a wrong casting total on the sheet for a spell with a Form requisite, because of a fault in its function `_computeCastingTotal`. The imported data is correct.
- arm5e and Hermetic Crafter use Deficient Arts in different ways: arm5e rounds up, and divides by 4 for two Deficient Arts. Hermetic Crafter rounds down, and divides by 2.

## Privacy

The module sends one request to `pewterrook.com` for each import: a GET with the ID of the character. It sends no data from the world.

## Faults and questions

Write an [issue](https://github.com/Rokkantparaszt/hermetic-crafter-foundry/issues). Add the text of the import report. The ID of a shared character lets everyone read that character, so give it only if you agree with that.

## Licences

- The program code is under the MIT licence. See `LICENSE`.
- The rules data in `main.js` is under CC BY-SA 4.0. See `ATTRIBUTION.md` and `RULES-LICENSE.md`.
