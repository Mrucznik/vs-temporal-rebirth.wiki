# Presets

This page is for server admins. Players: see [What happens when you die](What-Happens-When-You-Die).

A preset is a set of values for all settings of the penalty: the form, the place, the time, the return and the ritual. A preset does not change the Lives, Admin and Messages settings.

## The seven presets

| Preset | Summary | Form | Time | Ritual |
|---|---|---|---|---|
| `Ghost` | The default | Ghost at the place of death | until 06:00 the next day | next to the ghost; the player rises where the ghost is |
| `Rift` | For a team | Ghost at the place of death | until someone performs a ritual | at rifts; the player appears next to the caster |
| `Drifter` | The player keeps playing as a drifter | Zombie that looks like a drifter, no distance limit | half an hour | next to the drifter, revives it on the spot; alone in a rift for health |
| `Exile` | The player is sent to a set place | Normal player at the marked `start` place, up to 128 blocks from it | 24 h, then the player dies and returns with all lives | off |
| `Timeout` | A short ban | Banned | 24 h | at rifts, lifts the ban |
| `DontStarve` | As in Don't Starve | Ghost, free to fly anywhere | until it comes back at a rift | at rifts, also without a gear for health; the ghost can also come back alone at a rift |
| `Hardcore` | A long ban | Banned | 7 days | off |

### Comparison

Values in **bold** are set by the preset. The other values are the defaults.

<!-- preset-table -->
| Setting | Ghost | Rift | Drifter | Exile | Timeout | DontStarve | Hardcore |
|---|---|---|---|---|---|---|---|
| `OutOfLives` | Ghost | Ghost | **Zombie** | **Player** | **Ban** | Ghost | **Ban** |
| `Ghost.Visible` | WispAndEcho | WispAndEcho | WispAndEcho | WispAndEcho | WispAndEcho | WispAndEcho | WispAndEcho |
| `Zombie.Look` | Drifter | Drifter | **Drifter** | Drifter | Drifter | Drifter | Drifter |
| `Zombie.CanUseItems` | false | false | false | false | false | false | false |
| `Zombie.CanBuild` | false | false | false | false | false | false | false |
| `Zombie.CanUseBlocks` | false | false | false | false | false | false | false |
| `Zombie.CanTouchCreatures` | false | false | false | false | false | false | false |
| `Zombie.CanPickUp` | false | false | false | false | false | false | false |
| `Zombie.CanHit` | true | true | true | true | true | true | true |
| `Zombie.CanThrow` | true | true | true | true | true | true | true |
| `Zombie.Unstable` | true | true | true | true | true | true | true |
| `Zombie.DriftersIgnore` | true | true | true | true | true | true | true |
| `Exile.CanUseItems` | true | true | true | true | true | true | true |
| `Exile.CanBuild` | true | true | true | true | true | true | true |
| `Exile.CanUseBlocks` | true | true | true | true | true | true | true |
| `Exile.CanTouchCreatures` | true | true | true | true | true | true | true |
| `Exile.CanPickUp` | true | true | true | true | true | true | true |
| `Exile.CanHit` | true | true | true | true | true | true | true |
| `Place.At` | Body | Body | Body | **Fixed** | Body | Body | Body |
| `Place.Radius` | 24 | 24 | **0** | **128** | 24 | **0** | 24 |
| `Place.Group` | afterlife | afterlife | afterlife | afterlife | afterlife | afterlife | afterlife |
| `Place.Access` | All | All | All | All | All | All | All |
| `Time.Duration` | next day 06:00 | **forever** | **0.5h** | **24h** | **24h** | **forever** | **7d** |
| `Time.ShowTimer` | true | true | true | true | true | true | true |
| `Return.At` | Spawn | Spawn | **Spawn** | Spawn | Spawn | Spawn | Spawn |
| `Return.Lives` | 1 | 1 | 1 | **-1** | 1 | 1 | 1 |
| `Return.DieAtEnd` | false | false | false | **true** | false | false | false |
| `Return.HealthPercent` | -1 | -1 | -1 | -1 | -1 | -1 | -1 |
| `Return.SatietyPercent` | -1 | -1 | -1 | -1 | -1 | -1 | -1 |
| `Ritual.Where` | NearPlayer | **Rift** | **NearPlayer** | **Disabled** | **Rift** | **Rift** | **Disabled** |
| `Ritual.Range` | 8 | 8 | 8 | 8 | 8 | 8 | 8 |
| `Ritual.ReviveAt` | InPlace | **Caster** | **InPlace** | InPlace | **Caster** | **InPlace** | InPlace |
| `Ritual.CooldownHours` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `Ritual.CanLiftBan` | true | true | true | true | true | true | true |
| `Ritual.HealthCost` | 0 | 0 | **2** | 0 | 0 | **2** | 0 |
| `Ritual.HealthMin` | 5 | 5 | 5 | 5 | 5 | 5 | 5 |
| `Ritual.SelfAtRift` | false | false | **true** | false | false | **true** | false |
<!-- /preset-table -->

## Using a preset

- **In game:** `/rebirth preset` lists the presets. `/rebirth preset <name>` applies one. The name is not case-sensitive. The command **resets every setting outside Lives, Admin and Messages to its default**. Then it sets the values of the preset. Earlier changes to form, place, time, return and ritual are lost. The new settings apply to later deaths. Players who are already out of lives keep the settings from their death.
- **In the config file:** set `"ApplyPreset": "Exile"` and restart the server. The mod applies the preset and clears the field. The same rule applies: the mod keeps the Lives, Admin and Messages settings from the file.
- **In the [web configurator](Configuration#the-web-configurator):** pick a style, change the details, and load the result with `/rebirth import` or as a file.

## The four forms

| | |
|---|---|
| ![Ghost](images/M2-ghost.gif) **Ghost** (`Ghost`, `Rift`, `DontStarve`) | ![Zombie](images/M2-zombie.gif) **Zombie** (`Drifter`) |
| ![Exile](images/M2-exile.gif) **Exile** (`Exile`) | ![Ban](images/M2-ban.gif) **Ban** (`Timeout`, `Hardcore`) |

## Which preset to use

- **Ghost:** the default. A death is a long pause. A friend with a gear can end it early by standing next to the ghost; the player rises where the ghost is.
- **Rift:** for small groups where a player is almost always online. The ghost has no time limit and waits until a friend performs a ritual at a rift. The player appears next to that friend.
- **Drifter:** the player keeps playing for half an hour as a drifter. It cannot use items, open chests or build, but hits bare-handed and throws stones. Drifters leave it alone, and it sees the world as at zero temporal stability without harm. A friend with a gear next to it brings it back on the spot. Standing in an active rift for 5 seconds brings it back alone, for 2 of its maximum health. For "one life, then a drifter", set the world's starting lives to 1.
- **Exile:** the mod moves the player to the marked place. The player plays normally for 24 hours within 128 blocks of that place (`Place.Radius`). At the end the player dies (the items drop by the world's rules) and returns with all starting lives.
- **DontStarve:** death has a lasting price. The ghost has no time limit and can fly anywhere. At an active rift it comes back alone (it hangs in the rift for 5 seconds), or a living player calls it back there without a gear. Each such return takes 2 of its maximum health for good. A temporal gear offered to a rift gives the health back. A ritual with a gear still works and costs no health. See [Rituals](Rituals#rifts-take-health-and-give-it-back).
- **Timeout** and **Hardcore:** the player cannot join. In `Timeout`, a ritual at a rift lifts the ban. In `Hardcore` there is no ritual. Only the time or an admin ends the ban.

See [Afterlife Forms](Afterlife-Forms) for the player view of each form and the [Settings Guide](Settings-Guide#forms) for the settings.
