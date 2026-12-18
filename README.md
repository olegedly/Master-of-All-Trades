# Master of All Trades

A small Crusader Kings III mod that turns the player character into a master of
every lifestyle on game start, and stops any further lifestyle perk points or
lifestyle experience from accumulating.

## Installation

1. Clone or download this repository into your CK3 mod folder:

   - Linux: `~/.local/share/Paradox Interactive/Crusader Kings III/mod/Master of All Trades`
   - Windows: `Documents/Paradox Interactive/Crusader Kings III/mod/Master of All Trades`

2. Next to the `Master of All Trades` folder, create a file named
   `Master of All Trades.mod`:

   ```
   path="<full path to the Master of All Trades folder>"
   name="Master of All Trades"
   tags={
       "Gameplay"
   }
   supported_version="1.20.1.*"
   ```

3. Enable **Master of All Trades** in the CK3 launcher and start a new game.
   The mod must be active from the start of the game; it does not retrofit an
   existing save.

Built for CK3 1.20.1.x.

## What it does

When a new game starts, every human player character:

- Unlocks all **162** vanilla lifestyle perks, across every tree in all six
  lifestyles (Diplomacy, Martial, Stewardship, Intrigue, Learning, and
  Wandering). Perks the character already has are skipped, so no duplicate-perk
  errors are logged.
- Has any pre-existing lifestyle perk points cleared (up to 30 per lifestyle).
- Receives a permanent, hidden character modifier that prevents any further
  lifestyle experience gain.
- Receives no lifestyle experience from points of interest, event choices,
  activities, scripted effects, or great projects; the non-monthly XP multiplier
  is zeroed for every lifestyle.
- Receives no lifestyle perk points from event choices, activities, scripted
  effects, great projects, and similar sources whenever they already have all
  27 perks in that lifestyle.
- Has any stray unspent perk points automatically cleared each quarter. This is
  a safety net for events or other mods that bypass the XP suppression.

AI characters are not given the perks at start. The perk-point suppression is
conditional: any character that has already unlocked every perk in a lifestyle
will not accumulate more perk points in that lifestyle.

## How lifestyle XP is suppressed

CK3 computes lifestyle XP gain as:

```
(base_xp_gain + added_xp) * (1 + multiplier_bonuses)
```

The character modifier uses two exact zero factors instead of large negative
values (large negative `add` plus negative `mult` multiply into a huge positive
value and corrupt the XP total):

- **Monthly XP:** `base_xp_gain` is 25 for Diplomacy/Martial/Stewardship/
  Intrigue/Learning and 20 for Wandering. The modifier applies
  `monthly_lifestyle_xp_gain_add = -20` plus `-5` for each of the five main
  lifestyles, making the additive factor exactly 0. Positive multipliers then
  multiply zero.
- **Event/activity XP:** the non-monthly `*_lifestyle_xp_gain_mult` keys are set
  to `-1`, making the multiplier factor exactly 0. To keep that exact, the mod
  overrides the vanilla files that provide positive non-monthly XP bonuses
  (artifacts, court/flavor modifiers, etc.) and sets those bonuses to 0.
- **Monthly additive XP bonuses:** vanilla sources such as court guru tasks,
  camp/ecclesiastical buildings, monastic governments, and landless flavor
  modifiers are likewise set to 0 in the mod's copies so no positive monthly
  add can break the exact cancellation.

**Safety-net cleanup:** a hook on `quarterly_playable_pulse` runs
`master_of_all_trades_clear_perk_points_effect` for the flagged starting
character. Any unspent perk points that appear despite the XP suppression are
removed rather than left unspendable.

## Perk-point suppression

CK3 does not expose a hook that intercepts
`add_<lifestyle>_lifestyle_perk_points` calls, so this mod replaces the
`add_*_lifestyle_perk_points` calls in vanilla scripts with wrapper scripted
effects:

- `common/scripted_triggers/master_of_all_trades_triggers.txt` defines one
  "has all perks in this lifestyle" trigger per lifestyle (27 `has_perk`
  checks each).
- `common/scripted_effects/master_of_all_trades_effects.txt` defines
  `master_of_all_trades_add_<lifestyle>_perk_points_effect`, which only calls
  the real `add_*_lifestyle_perk_points` effect if the all-perks trigger is
  false.
- All **152** vanilla call sites across **42** vanilla files are rewritten to
  use those wrappers.

The mod overrides **51** vanilla files in total (42 perk-point call-site files
and 9 XP-bonus source files). It can conflict with other mods that override the
same files, including large overhauls such as Elder Kings 2.

## The "replace a perk point with another lifestyle" event

That is in **Elder Kings 2**, not vanilla CK3:

- Decision: `use_extra_perk_decision` — "Repurpose Knowledge"
  (`common/decisions/ek_lifestyle_decisions.txt`)
- Event: `ek_lifestyles.0050` — "Above and Beyond"
  (`events/ek_lifestyles/ek_lifestyle_events.txt`)

The decision requires all capstone perks of a lifestyle plus at least one
unspent perk point in that same lifestyle. The event grants a different reward
based on traits and current focus — several options add 1 perk point to a
different lifestyle. In its `after` block it spends 1 perk point from the
original maxed-out lifestyle, effectively repurposing the excess point.

Vanilla CK3 has no equivalent event. The closest vanilla logic is
`has_completed_current_lifestyle_trigger` in
`common/scripted_triggers/00_lifestyle_triggers.txt` and the witch-ritual
teacher check against `max_perk_amount_per_lifestyle` in `events/witch_events.txt`.

## Design notes

- The hook is `on_game_start_after_lobby`, which is when CK3 knows who the
  human players are. In multiplayer, every human player gets the perks.
- All perks are granted directly with `add_perk`, the same effect vanilla uses
  for its "unlock all Learning perks" scripted effect.
- A character flag prevents the start effect from being applied twice.
- The perk list and the 51 rewritten files were generated from CK3 1.20.1. If a
  future update or overhaul mod adds new lifestyle perks, changes these files,
  or adds new XP bonuses, the mod's copies need to be regenerated.
- If a save already has corrupted lifestyle XP from an older version of this
  mod, start a new game; the corruption is stored in the character's
  `lifestyle_xp` data.

## Files

- `descriptor.mod` — mod metadata
- `common/on_action/master_of_all_trades_on_actions.txt` — game-start hook
- `common/scripted_effects/master_of_all_trades_effects.txt` — perk unlock, modifier application, perk-point clear, and perk-point wrappers
- `common/scripted_triggers/master_of_all_trades_triggers.txt` — all-perks-per-lifestyle triggers
- `common/modifiers/master_of_all_trades_modifiers.txt` — no-lifestyle-XP modifier
- `common/` and `events/` — 51 overridden vanilla files
- `localization/<language>/master_of_all_trades_l_<language>.yml` — modifier text in every CK3 language: English, French, German, Spanish, Russian, Polish, Simplified Chinese, Japanese, and Korean
