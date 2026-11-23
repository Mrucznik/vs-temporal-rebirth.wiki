# Presets

A preset is a set of values for everything about what happens after the last life: the form, the place, the time, the return and the ritual. Lives, administration and messages are **not** touched by presets.

## The six presets

| Preset | In short | What the player becomes | Time | Ritual |
|---|---|---|---|---|
| `Classic` | The default, equal to 0.6.x behaviour | Ghost where they died | until 06:00 the next day | at rifts |
| `Rescue` | For a team | Ghost where they died | until someone performs a ritual | anywhere (after `/rebirth target`) |
| `Undead` | Stay in the game | Zombie, no distance limit | until 06:00 the next day | next to the zombie, revives them on the spot |
| `Exile` | Survive far away | Normal player at the marked `start` place, no distance limit | 24 h, then dies and returns with all lives | off |
| `Timeout` | A break | Banned | 24 h | at rifts lifts the ban |
| `Hardcore` | No mercy | Banned | 7 days | off |

### Side by side

Values in **bold** are set by the preset; the others are the defaults.

<!-- preset-table -->
| Setting | Classic | Rescue | Undead | Exile | Timeout | Hardcore |
|---|---|---|---|---|---|---|
| `OutOfLives` | Ghost | Ghost | **Zombie** | **Player** | **Ban** | **Ban** |
| `Ghost.Visible` | WispAndEcho | WispAndEcho | WispAndEcho | WispAndEcho | WispAndEcho | WispAndEcho |
| `Zombie.CanUseItems` | false | false | false | false | false | false |
| `Zombie.Glow` | true | true | true | true | true | true |
| `Place.At` | Body | Body | Body | **Fixed** | Body | Body |
| `Place.Radius` | 24 | 24 | **0** | **0** | 24 | 24 |
| `Place.Group` | afterlife | afterlife | afterlife | afterlife | afterlife | afterlife |
| `Place.Access` | All | All | All | All | All | All |
| `Time.Duration` | next day 06:00 | **forever** | next day 06:00 | **24h** | **24h** | **7d** |
| `Time.ShowTimer` | true | true | true | true | true | true |
| `Return.At` | Spawn | Spawn | **Spawn** | Spawn | Spawn | Spawn |
| `Return.Lives` | 1 | 1 | 1 | **-1** | 1 | 1 |
| `Return.DieAtEnd` | false | false | false | **true** | false | false |
| `Return.HealthPercent` | -1 | -1 | -1 | -1 | -1 | -1 |
| `Return.SatietyPercent` | -1 | -1 | -1 | -1 | -1 | -1 |
| `Ritual.Where` | Rift | **Anywhere** | **NearPlayer** | **Disabled** | Rift | **Disabled** |
| `Ritual.Range` | 8 | 8 | 8 | 8 | 8 | 8 |
| `Ritual.ReviveAt` | Caster | Caster | **InPlace** | Caster | Caster | Caster |
| `Ritual.CooldownHours` | 0 | 0 | 0 | 0 | 0 | 0 |
| `Ritual.CanLiftBan` | true | true | true | true | true | true |
<!-- /preset-table -->

## Using a preset

- In game: `/rebirth preset` lists presets, `/rebirth preset <name>` applies one. The name is not case-sensitive. Applying one **resets every setting outside Lives, Admin and Messages to its default** and then sets the preset's values, so any earlier tuning of form, place, time, return and ritual is replaced. The new settings apply to deaths from then on; players already out of lives keep what they had at the time of their death.
- In the config file: set `"ApplyPreset": "Exile"` and restart the server. The mod applies it and clears the field. Same rule: lives, admin and messages stay as in the file.
- In the [web configurator](Configuration#the-web-configurator): pick a style, adjust the details, then load the result with `/rebirth import` or upload the file.

## The four forms

| | |
|---|---|
| ![Ghost](images/M2-ghost.gif) **Ghost** (`Classic`, `Rescue`) | ![Zombie](images/M2-zombie.gif) **Zombie** (`Undead`) |
| ![Exile](images/M2-exile.gif) **Exile** (`Exile`) | ![Ban](images/M2-ban.gif) **Ban** (`Timeout`, `Hardcore`) |

## When to choose which

- **Classic**: the safe default. A death is a long pause, and a gear plus a rift shortens it.
- **Rescue**: small groups that always have someone around. The ghost waits forever, so nobody is lost for good as long as one friend has a spare gear.
- **Undead**: players who should keep playing, but weakened: they cannot use items, open chests or build.
- **Exile**: the penalty is a trip. The player is moved to the marked place, plays normally, and at the end of the 24 hours dies (the items drop by the world's rules) and comes back with all starting lives. This preset has **no distance limit** (`Place.Radius` 0), so the player may walk away from the marked place. Set a radius, or use a zone, if you want them held.
- **Timeout** and **Hardcore**: the player cannot join at all. `Timeout` lets friends lift the ban at a rift. `Hardcore` has no ritual: only the time (or an admin) frees them.

See [Afterlife Forms](Afterlife-Forms) for each form in detail.
