
This page is for server admins. Players: see [What happens when you die](What-Happens-When-You-Die).

The mod keeps all settings in one file: `ModConfig/temporalrebirth.json` in the data folder of the server. You can edit the file, change settings in game with [commands](Commands-and-Permissions), or create a file in the web configurator.

## The file

- **Format:** JSON with `//` comments. Settings are grouped. `"Lives": { "Count": ... }` is the key `Lives.Count`. Enum values are not case-sensitive.
- **Comments in the server language:** when the mod writes the file, it writes a comment above every setting. The language is the language of the server (English, Polish, German or Russian; English for any other language).
- **`ConfigVersion`:** the version of the file format. If the file is for a newer version of the mod, the mod reads what it can and shows a warning.
- **`ApplyPreset`:** empty by default. Write a preset name in it and restart the server. The mod applies the preset and clears the field. The mod keeps the Lives, Admin and Messages settings from the file. The preset replaces all other settings ([Presets](Presets#using-a-preset)).
- **Missing file:** the mod creates it with the default values. If a file lacks some settings, the mod adds them and rewrites the file.
- **`.bak` file:** each time the mod rewrites an existing file (a command, an import, a preset, a migration), it keeps the previous version as `temporalrebirth.json.bak`.
- **Broken file:** the mod never overwrites a broken file by itself.
  - If the JSON is not readable, the server uses the defaults and logs the reason. It does so until you fix the file.
  - If one setting is invalid or unknown, the mod uses the other settings and the default for that one. The log lists the setting with the accepted values. The mod does not change the file.
  - A command that changes a setting writes the file again. The previous file becomes the `.bak` file.
- **Changes in the file:** restart the server to apply them. Commands and `/rebirth import` apply at once. In both cases a setting applies to later deaths.

## Migration from 0.6.x

The mod converts a flat 0.6.x file (`LivesPerGear`, `ReturnMode`, ...) when the server starts. It keeps the old file as `.bak`.

| 0.6.x | New setting |
|---|---|
| `LivesPerGear` | `Lives.PerGear` |
| `GhostNoClip: true` | `OutOfLives: Spectator` |
| `GhostTetherRadius` | `Place.Radius` |
| `ReturnMode` / `ReturnAfterHours` / `NextDayResetHour` | `Time.Duration` (`forever`, `<n>h`, or `next day HH:00`) |
| `RitualRiftRange` (0 or less = off) | `Ritual.Range`, or `Ritual.Where: Disabled` |
| `RitualCooldownHours`, `RitualReviveAt` | `Ritual.CooldownHours`, `Ritual.ReviveAt` (`DeathSpot` becomes `Body`) |
| `ReturnHealthPercent` / `ReturnSatietyPercent` | `Return.HealthPercent` / `Return.SatietyPercent`, if they lowered the value of the game (below 100 and below 50) |

To keep the 0.6.x behavior, the converted file sets `Ghost.Visible: Nobody` and `Time.ShowTimer: false`. Players who are out of lives when you update keep their penalty. It uses the settings that were active at the first start of the new version.

## The web configurator

The configurator is a static web page. It creates a file or a command for you. Pick a style (preset), change the details, read what happens to the player, and copy the result. It has English, Polish, German and Russian. It does not connect to your server.

- **Address:** [mrucznik.github.io/vs-temporal-rebirth/configurator](https://mrucznik.github.io/vs-temporal-rebirth/configurator/). The source is `docs/configurator/index.html` in the [repository](https://github.com/Mrucznik/vs-temporal-rebirth). It also works from a local copy of the repository without a server.
- **Loading your settings:** "Load my settings" accepts a `temporalrebirth.json` file (also from 0.6.x, with or without comments), an import command, or a share link.
- **Applying the result:** download `temporalrebirth.json` into `ModConfig` and restart the server. Or paste the command `/rebirth import <code>` in game. This needs no restart. The configurator also shows the commands that mark places, the commands that create a zone from claims, and the commands that give privileges to moderators.
- **Not set by the configurator:** the world's `playerlives` (the page shows `/worldconfig playerlives <n>`) and the `Admin.*` switches (file only).

## `/rebirth import`

`/rebirth import <code>` applies a code from the configurator. The code describes the **complete** settings: the preset and the differences from it. Settings that the code does not contain return to their defaults, also Lives and Messages. The exception is the `Admin.*` switches: a code never changes them. The answer lists each changed setting (`Key: old → new`), names the `.bak` file with the previous settings, and lists everything that the mod could not read. If nothing changes, the answer says so. The command needs `Admin.AllowEdit` and the privilege `temporalrebirth.edit`.

Game chat and the server console take about 1000 characters a line. When the settings with many custom messages do not fit,
the configurator gives several commands instead of one: one with the settings and one or more with messages. Paste them all,
in any order. Each code says what it holds: the settings' code leaves the messages as they are, a messages' code changes
only the messages in it, and the answer names them. Together they set the same as one long code would.

## Full reference

The mod's schema (`docs/configurator/schema.js`) generates this reference. It matches the version of the mod. You can change a setting marked "File only" only in the file, not with `/rebirth config`.

<!-- reference -->
### Lives

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Lives.Count` | What costs a life. Downs and DownsFinalDeath need the Downed mod; without it deaths are counted.<br>`Deaths`: Death (Every death costs one life)<br>`Downs`: Being downed (3 lives = 3 downs, the next fatal hit is the last. Death after being downed costs nothing more, the player respawns. Death without being downed also costs a life)<br>`DownsFinalDeath`: Being downed, death takes all (3 lives = 3 downs, the next fatal hit is the last. Death takes all lives at once) | `Deaths`, `Downs`, `DownsFinalDeath` | `Deaths` | always |
| `Lives.PerGear` | Lives per temporal gear.<br>`-1` = world setting. As many as temporalGearRespawnUses in the world settings. | whole number -1…100; `-1` = world setting | `1` | always |
| `Lives.Max` | Limit of lives from gears. Whoever has this many lives gets no more from a gear.<br>`-1` = no limit. | whole number -1…1000 (not 0); `-1` = no limit | `-1` | always |

### What they become

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `OutOfLives` | What a player becomes after losing the last life.<br>`Ghost`: Ghost (Flies and watches but touches nothing. Cannot pass through walls)<br>`Spectator`: Spectator (Like a ghost, but passes through walls (the game's spectator mode))<br>`Drifter`: Drifter (Walks the world in a drifter's body, with restrictions. The look can be changed below)<br>`Exile`: Exile (Plays on. The place, the time and any limits you switch on hold them)<br>`Ban`: Ban (Cannot join the server) | `Ghost`, `Spectator`, `Drifter`, `Exile`, `Ban` | `Ghost` | always |
| `Ghost.Visible` | How others see it.<br>`Nobody`: Not at all<br>`Wisp`: Wisp (A floating ball of light. You cannot tell who it is)<br>`WispAndEcho`: Wisp and echo (A wisp, and for a player holding a temporal gear: a rippling silhouette with a name) | `Nobody`, `Wisp`, `WispAndEcho` | `WispAndEcho` | OutOfLives is Ghost |
| `Drifter.Look` | What it looks like.<br>`Drifter`: Drifter (The game's drifter body. When sneaking it crawls like one)<br>`Zombie`: Zombie (Its own body, tinted pale green, with a faint glow)<br>`Normal`: Normal player (Nothing sets it apart) | `Drifter`, `Zombie`, `Normal` | `Drifter` | OutOfLives is Drifter |
| `Drifter.CanUseItems` | Can use items. Weapons, tools, food, throwing, the gear. Without this it uses nothing in hand. Dropping an item is always allowed. | `true`, `false` | `false` | OutOfLives is Drifter |
| `Drifter.CanBuild` | Can place and break blocks. | `true`, `false` | `false` | OutOfLives is Drifter |
| `Drifter.CanUseBlocks` | Can use blocks. Doors, chests, ovens and other blocks that open or are worked. | `true`, `false` | `false` | OutOfLives is Drifter |
| `Drifter.CanTouchCreatures` | Can handle animals. Mounting, feeding, milking and other right clicks on a creature. | `true`, `false` | `false` | OutOfLives is Drifter |
| `Drifter.CanPickUp` | Can pick up items from the ground. | `true`, `false` | `false` | OutOfLives is Drifter |
| `Drifter.CanHit` | Can hit. People and creatures. Whoever cannot use items hits bare-handed. | `true`, `false` | `true` | OutOfLives is Drifter |
| `Drifter.CanThrow` | Can throw stones. Gets stones of the rock where it died, one every 3 seconds, up to 5 at once, and throws them as any player does. Thrown ones do not stay on the ground; they are gone after the return. | `true`, `false` | `true` | OutOfLives is Drifter |
| `Drifter.Unstable` | Temporal stability at zero. Sees the world as at the lowest stability, but loses no health to it and does not draw drifters. | `true`, `false` | `true` | OutOfLives is Drifter |
| `Drifter.DriftersIgnore` | Drifters do not attack it. Hostile drifters treat it as one of their own. Other creatures attack as usual. | `true`, `false` | `true` | OutOfLives is Drifter |
| `Exile.CanUseItems` | Can use items. Weapons, tools, food, throwing, the gear. Without this it uses nothing in hand. Dropping an item is always allowed. | `true`, `false` | `true` | OutOfLives is Exile |
| `Exile.CanBuild` | Can place and break blocks. | `true`, `false` | `true` | OutOfLives is Exile |
| `Exile.CanUseBlocks` | Can use blocks. Doors, chests, ovens and other blocks that open or are worked. | `true`, `false` | `true` | OutOfLives is Exile |
| `Exile.CanTouchCreatures` | Can handle animals. Mounting, feeding, milking and other right clicks on a creature. | `true`, `false` | `true` | OutOfLives is Exile |
| `Exile.CanPickUp` | Can pick up items from the ground. | `true`, `false` | `true` | OutOfLives is Exile |
| `Exile.CanHit` | Can hit. People and creatures. Whoever cannot use items hits bare-handed. | `true`, `false` | `true` | OutOfLives is Exile |

### Where they stay

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Place.At` | Where the player stays.<br>`Body`: Place of death<br>`Spawn`: Spawn point (Where the player usually respawns)<br>`Fixed`: Marked place (One for everyone, marked in game)<br>`Zone`: Zone (An area made of land claims. The player cannot leave it; others may enter) | `Body`, `Spawn`, `Fixed`, `Zone` | `Body` | OutOfLives is Ghost / Spectator / Drifter / Exile |
| `Place.Radius` | How far they can go (blocks). Not used by Zone.<br>`0` = no limit. | whole number 0…10000; `0` = no limit | `24` | OutOfLives is Ghost / Spectator / Drifter / Exile; Place.At is Body / Spawn / Fixed |
| `Place.Group` | Group whose claims form the zone. One word. The player does not have to belong to it. Only for Zone. | one word, up to 40 characters | `afterlife` | OutOfLives is Ghost / Spectator / Drifter / Exile; Place.At is Zone |
| `Place.Access` | What they may do in the zone. Only for Zone. The form's limits still apply.<br>`Traverse`: Only be there<br>`Use`: Use things (Doors, chests and other blocks, no building)<br>`All`: Build and break | `Traverse`, `Use`, `All` | `All` | OutOfLives is Drifter / Player; Place.At is Zone |

### For how long

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Time.Duration` | For how long. Real time, not game time. For example "12h", "7d", "next day 06:00" or "forever". | `"12h"`, `"0.5h"`, `"7d"`, `"next day 06:00"`, `"forever"` | `next day 06:00` | always |
| `Time.Offline` | Time runs offline. Off: only time spent in the game counts, so nobody can wait it out away from the server. With a ban the time always runs. | `true`, `false` | `true` | not with `forever` or a ban |
| `Time.ShowTimer` | Timer on screen. The player always sees at the top of the screen how long until they return. | `true`, `false` | `true` | OutOfLives is Ghost / Spectator / Drifter / Exile; Time.Duration is not forever |

### Return

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Return.At` | Where they come back. When the time is up or an admin brings them back.<br>`Spawn`: Spawn point<br>`Body`: Place of death<br>`Fixed`: Marked place (One for everyone, marked in game) | `Spawn`, `Body`, `Fixed` | `Spawn` | always |
| `Return.Lives` | With how many lives.<br>`-1` = starting lives. | whole number -1…100 (not 0); `-1` = starting lives | `1` | always |
| `Return.DieAtEnd` | Dies just before returning. Items drop by the world's rules, but this death costs no life. Without it they return with everything they have. | `true`, `false` | `false` | OutOfLives is Drifter / Player; Time.Duration is not forever |
| `Return.HealthPercent` | Health on return (%).<br>`-1` = as in the game. Full health. | whole number -1…100 (not 0); `-1` = as in the game | `-1` | always |
| `Return.SatietyPercent` | Satiety on return (%).<br>`-1` = as in the game. The game leaves 50%. | whole number -1…100; `-1` = as in the game | `-1` | always |

### Revival ritual

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Ritual.Where` | Where the ritual works. A normal, living player holds a temporal gear for 3.5 s and brings another back before their time. The gear is used up.<br>`Disabled`: Off (Players cannot bring each other back)<br>`Rift`: At rifts (Rifts must be enabled in the world (they are by default))<br>`NearPlayer`: Next to the player (You have to stand next to the one you revive, and they must be online. The one you look at is revived; with several nearby and none looked at, a choice opens)<br>`FixedPlace`: At a marked place (Marked in game)<br>`Anywhere`: Anywhere (The gear opens a list of who is waiting; there it can also bind you to the place as usual. /rebirth target &lt;player> chooses in advance) | `Disabled`, `Rift`, `NearPlayer`, `FixedPlace`, `Anywhere` | `NearPlayer` | always |
| `Ritual.Range` | How close you have to stand (blocks). For Rift, NearPlayer and FixedPlace. | whole number 1…256 | `8` | Ritual.Where is Rift / NearPlayer / FixedPlace |
| `Ritual.ReviveAt` | Where the revived player appears.<br>`Caster`: Next to the reviver (Can be used as a teleport to a friend)<br>`InPlace`: Where they are (No teleport, at the nearest safe spot on the ground)<br>`Body`: Place of death<br>`Spawn`: Spawn point | `Caster`, `InPlace`, `Body`, `Spawn` | `InPlace` | Ritual.Where is Rift / NearPlayer / FixedPlace / Anywhere |
| `Ritual.CooldownHours` | Break before the same player can be revived again (hours).<br>`0` = no break. | number 0…8760; `0` = no break | `0` | Ritual.Where is Rift / NearPlayer / FixedPlace / Anywhere |
| `Ritual.CanLiftBan` | The ritual lifts a ban. | `true`, `false` | `true` | OutOfLives is Ban; Ritual.Where is Rift / FixedPlace / Anywhere |
| `Ritual.NeedsGear` | A revival needs a temporal gear. Without this a living player can also revive with a bare hand: where the ritual works, they hold the right button. The revived player then pays with health (below). The gear still works. | `true`, `false` | `true` | Ritual.Where is not Disabled; OutOfLives is not Ban |
| `Ritual.HealthCost` | Cost of coming back in health (bars). The revived player loses this much maximum health for good when coming back without a gear: revived by a bare hand, or alone. A gear offered at the place set below gives the same back.<br>`0` = free. | whole number 0…50; `0` = free | `0` | OutOfLives is not Ban |
| `Ritual.GearPaysHealth` | A ritual with a gear costs health too. Then it is always paid, and the gear is an extra condition, not a stand-in for health. | `true`, `false` | `false` | Ritual.HealthCost is not 0; Ritual.Where is not Disabled; OutOfLives is not Ban |
| `Ritual.HealthMin` | Least health that must remain (bars). Whom coming back would push below this comes back only by a ritual with a gear, for free. | whole number 1…50 | `5` | Ritual.HealthCost is not 0; OutOfLives is not Ban |
| `Ritual.Self` | Can come back alone. A ghost hangs in this place for a few seconds (a drifter or exile stands in it) and comes back to life. It pays with health, as above.<br>`Disabled`: No<br>`Rift`: At rifts (In an active rift)<br>`FixedPlace`: At a marked place (Marked in game (/rebirth point set self). Without it: the same place as the ritual) | `Disabled`, `Rift`, `FixedPlace` | `Disabled` | OutOfLives is Ghost / Spectator / Drifter / Exile |
| `Ritual.Offer` | Where a gear gives lost health back. Whoever lost health offers a gear and gets back as much as coming back costs.<br>`Disabled`: Nowhere (Lost health does not come back)<br>`Rift`: At rifts (Looking at an active rift)<br>`FixedPlace`: At a marked place (Marked in game (/rebirth point set offer). Without it: the same place as the ritual)<br>`Anywhere`: Anywhere (The gear opens a choice: give it for health, or bind to the place as usual) | `Disabled`, `Rift`, `FixedPlace`, `Anywhere` | `Rift` | Ritual.HealthCost is not 0; OutOfLives is not Ban |

### Administration

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Admin.AllowEdit` | Changing settings. /rebirth preset, config, import. Viewing always works.<br>Privilege `temporalrebirth.edit`. File only. | `true`, `false` | `true` | always |
| `Admin.AllowPoints` | Marking places. /rebirth point set, point clear.<br>Privilege `temporalrebirth.points`. File only. | `true`, `false` | `true` | always |
| `Admin.AllowRevive` | Bringing players back early. /rebirth revive. Also offline players and those banned by the mod.<br>Privilege `temporalrebirth.revive`. File only. | `true`, `false` | `true` | always |
| `Admin.AllowSetLives` | Changing the number of lives. /rebirth setlives. More than 0 brings a player back. To take all lives at once: set 0, then /entity cmd &lt;player> kill.<br>Privilege `temporalrebirth.setlives`. File only. | `true`, `false` | `true` | always |

### Messages

| Key | Placeholders | Built-in text (English) |
|---|---|---|
| `Messages.Ban` | `{time}` `{player}` | You are out of lives. You can return: {time}. |
| `Messages.Ghost` | `{player}` | Your last life is spent. You linger as a ghost, watching the world you left. |
| `Messages.Spectator` | `{player}` | Your last life is spent. All you can do now is watch. |
| `Messages.Drifter` | `{player}` | Your last life is spent, yet the body keeps walking. |
| `Messages.Exile` | `{player}` | Your last life is spent. For a while, this is where you stay. |
| `Messages.ReturnAt` | `{time}` | You will return to life: {time}. |
| `Messages.NoReturn` | — | Time will not set you free. |
| `Messages.TooFar` | — | Something holds you here. You cannot go any farther. |
| `Messages.Timer` | `{time}` | Back in {time} |
| `Messages.Returned` | `{player}` | You have returned from beyond. |
| `Messages.RevivedRitual` | `{caster}` `{player}` | {caster} offered a temporal gear. You are alive again. |
| `Messages.RevivedAdmin` | `{player}` | An unseen hand pulls you back into the world. |
| `Messages.RitualDone` | `{player}` | The gear shatters. {player} will walk again. |
| `Messages.RitualNobody` | — | Silence. Nobody is waiting to come back. |
| `Messages.RitualChoose` | `{players}` | More than one player is waiting: {players}. Choose with /rebirth target &lt;name>, then offer the gear again. Not sent since 0.10: a window replaced it. |
| `Messages.RitualCooldown` | `{player}` `{time}` | {player} cannot be called back yet. Try again after: {time}. |
| `Messages.GearLives` | `{count}` `{lives}` | The gear binds you to this place. Lives: +{count}, {lives} in total. |
| `Messages.LivesFull` | `{lives}` | You already have {lives} lives; gears will not give you more. |
| `Messages.AnnounceOut` | `{player}` | {player} has lost their last life. |
| `Messages.AnnounceRitual` | `{caster}` `{player}` | {caster} brought {player} back to life. |
| `Messages.AnnounceReturned` | `{player}` | {player} has returned from beyond. |

<!-- /reference -->

## See also

[Presets](Presets) | [Commands and Permissions](Commands-and-Permissions) | [Messages and Translations](Messages-and-Translations)
