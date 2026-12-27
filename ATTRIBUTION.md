# Attribution for the rules pack

Hermetic Crafter is an unofficial, fan-made tool. It is not published, approved or endorsed by Trident, Inc. d/b/a Atlas Games or by Paradox Interactive AB.

## Ars Magica (Atlas Games)

Based on the material for Ars Magica, ©1993–2024, licensed by Trident, Inc. d/b/a Atlas Games®, under Creative Commons Attribution-ShareAlike 4.0 International license 4.0 ("CC-BY-SA 4.0").

- Licence: https://creativecommons.org/licenses/by-sa/4.0/
- Ars Magica Open License page: https://atlas-games.com/openars
- Source for the core pack: the *Ars Magica Definitive Edition* core rules.

## Definitive Edition text

The core pack is built from the Definitive Edition text, in the Markdown transcription at https://github.com/OriginalMadman/Ars-Magica-Open-License (commit `5384ec89ff2c9c201157b1df346f5d84b9452272`). That transcription is based on the same Atlas Games material and uses the same licence.

From this text come all names, numbers, page numbers and texts of these files: `core/abilities.json`, `core/virtues-flaws.json`, `core/spells.json`, `core/creatures.json`, `core/houses.json`, `core/weapons.json`, `core/armor.json`, `core/arts.json`, `core/spell-guidelines.json`, `core/creature-qualities.json`, `core/constants.json` and `core/help.json`.

## Armarius

The core pack was first built from the rules catalogs of **Armarius**, a saga manager for Ars Magica, © 2026 apoapsis. All rules content is now taken from the Definitive Edition text. From the Armarius catalogs the pack keeps identifiers only.

- Repository: https://github.com/apoapsis138/Armarius
- Version used: commit `23280bbed3a90fb6621f2dcd6e153d8b0e2b334d`, retrieved on 2026-12-02.
- Licence of these catalogs: the Armarius file `NOTICE.md` says that the adapted rules text, which includes the catalogs in `data/*_catalog.json`, is "also available on their own under CC BY-SA 4.0".
- No Armarius program code is used. The Armarius program is licensed under the GNU GPL v3; that licence does not apply to this rules pack.

What still comes from the Armarius catalogs:

- The `armariusId` field of each entry, and the entry ids that are made from it. The Armarius importer uses them.
- The parameter keys of template entries (for example `{ability}` in "Affinity with {ability}"). Saved characters and the importer use them.
- The names of the 16 effect types (`appliesTo`, for example `art_score_effective`). The values of the effects are written from the Definitive Edition text.

The machine data of `core/virtues-flaws.json` (`param`, `effects`, `notApplied`, `repeatable`, `maxCount`, `maxPerParam`, `audience`, `grantedBy`) is written from the Definitive Edition text. Workers that read only that text and the field rules wrote the values (`phase0/convert/cleanroom/`). The result was then compared with the Armarius values as a check (`phase0/convert/cleanroom/diff-final.tsv`); each difference was decided by the Definitive Edition text.

## Changes made for Hermetic Crafter

- Only entries from the Definitive Edition core rules are in the core pack.
- The entries are in the Hermetic Crafter pack format: Art names are replaced with Art IDs, and each entry has a `pack` field.
- Markdown marks were removed from the text. Short forms in the spell statistics ("Mom", "Ind") and in the Armor Table ("Metal Reinf Leather") are written out. Weapon names use the normal word order ("Short Spear" for "Spear, Short").
- The `summary` of each Virtue and Flaw is the first sentence of its Definitive Edition text.
- The creature entries are read from the stat blocks of chapter 13 (`phase0/convert/de-creatures.ts`). Values that the text gives only as prose are in the hand file `phase0/convert/creatures.core.json`. The names of Virtues, Flaws, Qualities and Abilities were linked to the entries of the pack.
- The conversion is done by the script `phase0/convert/convert.ts` (readers in `phase0/convert/de-text.ts`).

## Trademarks

Ars Magica Open License Logo ©2024 Trident, Inc. The Ars Magica Open License Logo, Ars Magica, and Mythic Europe are trademarks of Trident, Inc., and are used with permission.

Order of Hermes, Tremere, Doissetep, and Grimgroth are trademarks of Paradox Interactive AB and are used with permission.
