# New factions, units and heroes

A mod can add a whole faction to the game: its name, colours and lore, its own units and up to two heroes who lead it.
You build everything from pieces the game already has. Each new unit starts as a copy of a built-in unit, each faction
borrows a built-in faction's look, and each hero borrows a built-in hero's portrait and figure. Then you change the
numbers, the names and the text.

It takes three files in your mod folder, plus your text:

- `race_definitions.json` adds factions.
- `unit_definitions.json` adds units, to your faction or to a built-in one.
- `hero_definitions.json` adds heroes to your faction.
- `localization_overrides.json` holds the names and text, the same file you use for any other text.

You can use `unit_definitions.json` on its own to give a built-in faction new units. A hero needs a faction from
`race_definitions.json`, and a faction needs at least one unit.

[`ExampleRaceMod/`](../ExampleRaceMod/) is a complete faction you can copy: the Bastion March, with four units and two
heroes.

## Keys

Everything you add has a `key`: your own name for it, such as `BastionMarch` or `GateWardens`. The key is how your
files refer to each other, and it is the text key for the thing's name.

- A key cannot be empty, cannot contain `/` or `.`, and cannot start or end with a space.
- A faction's key cannot be a built-in faction's name, and a unit's key cannot be a built-in unit's name.
- Each key is used once per file in your mod.
- Every key needs an English line in your `localization_overrides.json`. That line is the name players see.

## `race_definitions.json`

```json
{
    "races": [
        {
            "key": "BastionMarch",
            "donor": "IronLegion",
            "primaryColor": { "r": 0.11, "g": 0.42, "b": 0.44, "a": 1.0 },
            "secondaryColor": { "r": 0.91, "g": 0.86, "b": 0.72, "a": 1.0 },
            "accentColor": { "r": 0.72, "g": 0.52, "b": 0.22, "a": 1.0 },
            "passiveFrom": "Gruntkin",
            "passiveNumbers": { "weaponStrengthPerStack": "3", "maxStacks": "6", "healthThreshold": "0.25" },
            "campaignBonusFrom": "IronLegion",
            "storyActs": [ 2 ]
        }
    ]
}
```

| Field | Type | Notes |
|---|---|---|
| `key` | string | your name for the faction |
| `donor` | string | a built-in faction, for example `IronLegion`. Your faction uses its map region, card background, crest art, base and music. |
| `primaryColor`, `secondaryColor`, `accentColor` | colour | each needs `r`, `g`, `b` and `a`, from 0 to 1. `a` must be above 0, so write `1.0`. A colour you leave out counts as a mistake. |
| `passiveFrom` | string | optional. A built-in faction whose battle passive your faction runs. Leave it out for no passive. |
| `passiveNumbers` | object | optional. That passive's numbers, below. |
| `campaignBonusFrom` | string | optional. A built-in faction whose campaign bonus your faction's heroes have. Leave it out for no bonus. |
| `storyActs` | list of numbers | optional. The story acts (1 to 3) where your faction can be the enemy. Leave it out to keep it out of the story. |

A faction no unit joins is skipped with a problem on the Mods panel.

### Passive

`passiveFrom` and `campaignBonusFrom` each take one of these eight names:
`IronLegion`, `Gruntkin`, `RavenHost`, `TaelindorForest`, `SanguineCourt`, `SakuraDynasty`, `DeepstoneHold`,
`DrakosaurBrood`.

| `passiveFrom` | Passive |
|---|---|
| `IronLegion` | Iron Resolve |
| `Gruntkin` | Crashing Horde |
| `RavenHost` | Deathcry |
| `TaelindorForest` | Hunter's Patience |
| `SanguineCourt` | fearless immunities |
| `SakuraDynasty` | Kensei's Eye |
| `DeepstoneHold` | Oathcarved |
| `DrakosaurBrood` | Pack Instinct |

The passive counts your faction's own squads. Borrowing Crashing Horde, for example, gives a bonus for each other
squad of your faction, not for Gruntkin squads.

`passiveNumbers` uses the field names from that passive's block in
[`race_bonus_overrides.json`](../README.md#race_bonus_overridesjson--race-passive-tuning), written as strings the same
way. A field you leave out keeps the game's number. `updateInterval` is ignored here, and so is a field the passive
does not have.

### Campaign bonus

| `campaignBonusFrom` | Campaign bonus |
|---|---|
| `IronLegion` | Imperial Edict |
| `Gruntkin` | Endless Hordes |
| `RavenHost` | Elite Ravagers |
| `TaelindorForest` | Heavensong |
| `SanguineCourt` | Raise Dead |
| `SakuraDynasty` | Bushido Discipline |
| `DeepstoneHold` | Stonevein Salvagers |
| `DrakosaurBrood` | Eat Captives |

Endless Hordes and Eat Captives heal your faction's units. Bushido Discipline asks for an army of your faction alone.
Raise Dead still raises Sanguine Court units.

### As an enemy

Your faction can fight as an enemy army in the March and in the endless acts after the story, and in each story act
`storyActs` names. To do that its units must cover every rarity tier enemy armies use: at least one `Common`, one
`Uncommon`, one `Rare` and one `Legendary` unit. With a tier missing, the Mods panel says which one, and the faction
never fights as an enemy. It still shows everywhere else. An enemy army of your faction uses only your units. One of
your heroes leads it, or a hero of the donor faction if your faction has none.

## `unit_definitions.json`

```json
{
    "units": [
        {
            "key": "GateWardens",
            "donor": "FieldPikemen",
            "race": "BastionMarch",
            "rarityTier": "Uncommon",
            "meleeDefense": "44",
            "armor": "45",
            "leadership": "45",
            "speed": "26",
            "standardShields": "true"
        }
    ]
}
```

| Field | Type | Notes |
|---|---|---|
| `key` | string | your name for the unit |
| `donor` | string | a built-in unit from the [unit name reference](../README.md#unit-name-reference). Your unit starts as a full copy: looks, sounds, icon, recruit figure, formation, stats and attributes. |
| `race` | string | optional. The faction the unit joins: a built-in faction's name, or a mod faction's key. Leave it out to keep the donor's faction. |
| any stat field | string | optional. Every field from [`unit_overrides.json`](../README.md#unit_overridesjson--unit-stats) with the same name and meaning, written as a string. A field you leave out keeps the donor's value. |

- The donor must be a unit you can recruit in this build. Spell summons, retired units and unit slots are refused.
- `race` can name a faction from another mod that loads earlier or later. Your own mod's factions are checked first.
- `rarityTier` `Legendary` is allowed only for a unit in a mod faction. Towns, rewards and card packs never offer a
  Legendary unit, so it fights for the enemy, as a hero's signature unit and in custom battle.
- A unit has no description text. Its name is the key's English line.

Your units join their faction's roster, so they show wherever the game offers that faction's units: recruiting, card
packs, battle rewards, the tavern, the warband screen, custom battle and enemy armies. They show in the Collection
too, but never count as collected, so collection totals stay the same.

### A unit with its own look

A unit keeps its donor's model unless you give it one. Put a baked model in `unit_visuals/<key>/`, named after your
unit's key, and set `unitName` in its `unit.json` to the same key. Everything in the
[`unit_visuals/` section](../README.md#unit_visuals---unit-models) applies, and the bow and sword rule and the rider
rule follow the donor. A folder can only reskin a unit from your own mod. If the folder has a problem, your unit keeps
the donor's look and the Mods panel says why.

## `hero_definitions.json`

```json
{
    "heroes": [
        {
            "key": "CaptainOrsa",
            "race": "BastionMarch",
            "donor": 1,
            "startingGold": 12,
            "signatureUnit": "GateWardens",
            "signatureSpell": "Shieldwall",
            "startingArmyUnits": ["GateWardens", "CrossbowMilitia", "CrossbowMilitia", "FieldPikemen"],
            "statRules": [
                {
                    "localizationKey": "CaptainOrsaBonus1Title",
                    "condition": { "filterKind": "UnitName", "unitNames": ["GateWardens"] },
                    "stat": "MeleeDefense",
                    "magnitudeKind": "Flat",
                    "value": "6"
                },
                {
                    "localizationKey": "CaptainOrsaBonus1Title",
                    "condition": { "filterKind": "UnitName", "unitNames": ["GateWardens"] },
                    "stat": "Leadership",
                    "magnitudeKind": "Flat",
                    "value": "10"
                },
                {
                    "localizationKey": "CaptainOrsaBonus2Title",
                    "condition": { "filterKind": "Unconditional" },
                    "stat": "MeleeAttack",
                    "magnitudeKind": "Flat",
                    "value": "4"
                }
            ]
        }
    ]
}
```

| Field | Type | Notes |
|---|---|---|
| `key` | string | your name for the hero |
| `race` | string | a mod faction's key. A built-in faction is refused. |
| `donor` | number | a built-in hero's `heroID` (1 to 16, see [`hero_overrides.json`](../README.md#hero_overridesjson--hero-roster-data)). Your hero uses that hero's portrait, figure and map statue. Write it as a number, without quotes. |
| `startingGold` | number | above 0, written as a number without quotes |
| `signatureUnit` | string | one of your mod's unit keys on the hero's faction. It can be `Legendary`. |
| `signatureSpell` | string | a spell every hero can take, or a built-in hero's signature spell, for example `Shieldwall` or `Sunder` |
| `startingArmyUnits` | list of strings | at least one unit: your mod's unit keys or built-in unit names |
| `statRules` | list | optional. The hero's stat bonuses, below. |
| `attributeRules` | list | optional. The attributes the hero grants, below. |

- A faction can have two heroes. A third is refused. The first hero is open from the start, and the second opens
  once the first wins a run.
- The starting army must cost no more than `startingGold`. If it costs more, the game refuses the hero and the Mods
  panel shows a line with the army's cost and the gold. In the example, Captain Orsa's army costs 12 of her 12 gold.

### Bonus rules

`statRules` and `attributeRules` take the same entries as
[`hero_bonus_rules.json`](../README.md#hero_bonus_rulesjson--hero-and-faction-battle-bonuses), without `heroID`. A
condition can name your unit keys in `unitNames` and a mod faction's key in `requiredEnemyRace`.

Set each rule's `localizationKey` to `<key>Bonus1Title` or `<key>Bonus2Title`. A rule with `<key>Bonus2Title` shows
under the hero's second bonus, and any other rule under the first.

## Text

All text goes in your mod's [`localization_overrides.json`](../README.md#localization_overridesjson--text-and-translations).
Each key needs an `en` line. Add other languages on top; a language without a line shows the English.

| Key | Holds | Needed |
|---|---|---|
| `<faction key>` | the faction's name | yes |
| `<faction key>Lore` | the faction's lore, on the Collection's Lore tab | no |
| `<unit key>` | the unit's name | yes |
| `<hero key>` | the hero's name | yes |
| `<hero key>Bonus1Title` | the first bonus's short name | yes |
| `<hero key>Bonus1` | what the first bonus does | yes |
| `<hero key>Bonus2Title` | the second bonus's short name | yes |
| `<hero key>Bonus2` | what the second bonus does | yes |
| `<hero key>Desc` | one line about the hero | no |
| `<hero key>Lore` | the hero's lore | no |

```json
{
    "overrides": [
        { "locale": "en", "key": "BastionMarch", "text": "The Bastion March" },
        { "locale": "de", "key": "BastionMarch", "text": "Die Bastionsmark" },
        { "locale": "en", "key": "GateWardens", "text": "Gate Wardens" },
        { "locale": "en", "key": "CaptainOrsa", "text": "Captain Orsa Vell" },
        { "locale": "en", "key": "CaptainOrsaBonus1Title", "text": "Hold the Gate" },
        { "locale": "en", "key": "CaptainOrsaBonus1", "text": "Gate Wardens gain +6 [MeleeDefense] and +10 [Leadership]" }
    ]
}
```

Bonus text is written by hand, as for any hero. When you change a rule's `value`, change the matching `<hero key>Bonus1`
or `<hero key>Bonus2` line too. Use [keyword tags](../README.md#keyword-tags) such as `[MeleeDefense]` for stats.

## Limits

- 4 mod factions in all, across every mod. A fifth is refused.
- 256 mod units in all, across every mod. A 257th is refused.
- 2 heroes per faction.

Mods take these places in load order, top of the Mods list first. When the places run out, the Mods panel names what
was refused.

## Load order and saves

Your factions and units take their places in Mods list order. The same list in the same order gives the same places
every time, so keep your list in one order while you play.

- A saved run remembers which mod content it used. If one of those mods is off, missing or moved in the list, the
  main menu's Continue tells you which mods to turn back on, in their old order, and does not touch the save. Put the
  list back and Continue works again.
- A replay that used mod content asks for the same mods before it plays.
- Your heroes keep their own wins, unlocks and token looks whatever mods you add, remove or move. They are saved under
  your mod's folder name and the hero's `key`, so renaming either one starts that hero over. While your mod is off,
  no other hero shows them, and they come back when you turn it on again.
- If another mod also adds heroes to your faction, the hero that loads first is the one a win unlocks the others from.
  Moving the mods in the list can change which hero that is.
- Very rarely, two heroes' keys give the same saved number. The second one is then refused, and the Mods panel says
  to rename its `key`.

## Where mod factions show

- **Commander screen:** your heroes, on the page after the built-in factions.
- **Collection:** your faction's own tab, with its name, crest, colours, units and lore, and a Heroes tab when it has
  heroes.
- **Custom battle:** your faction can be picked for either side.
- **Campaign:** as an enemy (see [As an enemy](#as-an-enemy)), and through your hero's own runs. A mod faction has no
  towns.

They never show in versus, co-op or Daily Runs. A run with a mod hero earns no achievements, stats or records, and
leaderboards and ranked play are off while any mod is loaded.

## When something is wrong

The game checks every entry when it starts. An entry with a mistake is skipped, and the rest of your mod still loads.
Each problem shows on the **Mods** menu as a red warning sign next to your mod. Hover it to see the problems, with the
file, the entry's key and what to fix. It lists the first 8 and a count of the rest. The game's log, `Player.log` in
the folder that holds your `Mods` folder, has every problem on a line starting `[ModOverride]`.

Some mistakes skip only part of an entry. A bad `passiveFrom` costs your faction its passive, a bad
`campaignBonusFrom` costs it its campaign bonus and a number outside 1 to 3 in `storyActs` is ignored. The faction
still loads.

## The example: the Bastion March

[`ExampleRaceMod/`](../ExampleRaceMod/) adds the Bastion March, border wardens who never stood down.

- **The faction** borrows the Iron Legion's look in teal, ivory and bronze. It runs Crashing Horde with its own numbers
  (+3 Weapon Strength a stack, up to 6 stacks, for squads above 25% health), its heroes have Imperial Edict, and it can
  be the enemy in act 2.
- **Four units**, one of each rarity, so it can fight as an enemy: Crossbow Militia (Common, from Arbalesters), Gate
  Wardens (Uncommon, from Field Pikemen), Oath Sergeants (Rare, from Imperial Templars) and Last Wardens (Legendary,
  from Ashguard). Gate Wardens have their own model in `unit_visuals/GateWardens/`.
- **Two heroes:** Captain Orsa Vell (Edric's look, Shieldwall, 12 gold) and Marshal Brennick (Last Wardens as his
  signature unit, Sunder, 16 gold).

To try it, copy the folder into your `Mods` folder and restart the game. Open the Collection to see the faction, then
pick Captain Orsa on the commander screen.
