# Configuration

All settings live in one file, `ModConfig/temporalrebirth.json` in the server's data folder. You can edit it by hand, change settings in game with [commands](Commands-and-Permissions), or build one in the web configurator.

## The file

- **Format:** JSON with `//` comments. Keys are grouped (`"Lives": { "Count": ... }` is the key `Lives.Count`). Enum values are not case-sensitive.
- **Comments in the server language.** When the mod writes the file, it puts a comment above every setting in the server's language (English, Polish, German or Russian; English for any other).
- **`ConfigVersion`** is the format version. A file made for a newer version of the mod is read as far as possible, with a warning.
- **`ApplyPreset`** is empty by default. Put a preset name in it and restart: the mod applies the preset and clears the field. Lives, administration and messages keep what the file says; everything else is replaced by the preset ([Presets](Presets#using-a-preset)).
- **A missing file** is created with defaults. A file that lacks some settings is completed and rewritten.
- **`.bak` on every rewrite.** Each time the mod rewrites an existing file (a command, an import, a preset, a migration) the previous version is kept as `temporalrebirth.json.bak`.
- **A broken file** is never overwritten by the mod on its own. If the JSON cannot be read, the server runs on defaults until you fix it and logs why. If a single setting is invalid or unknown, the others are used, that one keeps its default, the log lists it with the accepted values, and the file is left as it is. (Note: a command that changes a setting writes the file afresh, with the previous file as `.bak`.)
- **Changes made in the file** need a server restart. Commands and `/rebirth import` apply at once. Either way, a setting applies to deaths from then on.

## Migration from 0.6.x

A flat 0.6.x file (`LivesPerGear`, `ReturnMode`, ...) is recognised and converted when the server starts. The old file is kept as `.bak`.

| 0.6.x | Becomes |
|---|---|
| `LivesPerGear` | `Lives.PerGear` |
| `GhostNoClip: true` | `OutOfLives: Spectator` |
| `GhostTetherRadius` | `Place.Radius` |
| `ReturnMode` / `ReturnAfterHours` / `NextDayResetHour` | `Time.Duration` (`forever`, `<n>h`, or `next day HH:00`) |
| `RitualRiftRange` (0 or less = off) | `Ritual.Range`, or `Ritual.Where: Disabled` |
| `RitualCooldownHours`, `RitualReviveAt` | `Ritual.CooldownHours`, `Ritual.ReviveAt` (`DeathSpot` becomes `Body`) |
| `ReturnHealthPercent` / `ReturnSatietyPercent` | `Return.HealthPercent` / `Return.SatietyPercent`, when they lowered the game's value (below 100 and below 50) |

To keep the look of 0.6.x, the converted file sets `Ghost.Visible: Nobody` and `Time.ShowTimer: false`. Players who were out of lives when you updated are kept and bound to the settings in force at the first start of the new version.

## The web configurator

![The web configurator](images/M5.gif)

A static page that builds a file or a command for you: pick a style (preset), adjust the details, see what awaits the player, then copy the result. It is available in English, Polish, German and Russian. It does not talk to your server.

- **Where:** the page is `docs/configurator/index.html` in the [repository](https://github.com/Mrucznik/vs-temporal-rebirth). At the time of writing it is **not yet published** as a website, so open that file in a browser from a copy of the repository (it needs no server).
- **Loading what you have:** "Load my settings" accepts a `temporalrebirth.json` (also from 0.6.x, with or without comments), an import command, or a share link.
- **Getting it onto the server:** download `temporalrebirth.json` into `ModConfig` and restart, **or** paste the `/rebirth import <code>` command in game, no restart needed. It also shows the commands for marking places and for creating a zone from claims, and the commands that give moderators the privileges.
- **What it does not set:** the world's `playerlives` (a world setting; the page shows `/worldconfig playerlives <n>`) and the `Admin.*` switches (file only).

## `/rebirth import`

![Import and the change list](images/W18.gif)

`/rebirth import <code>` takes the code the configurator made. The code describes the **complete** settings: the preset plus what differs from it. What is not in it returns to its default (lives and messages too), except the `Admin.*` switches, which are never changed by a code. The answer lists every setting that changed (`Key: old → new`), names the `.bak` file where the previous settings are kept, and lists anything it could not read. If nothing changes it says so. Needs `Admin.AllowEdit` and the privilege `temporalrebirth.edit`.

## Full reference

Generated from the mod's own schema (`docs/configurator/schema.js`), so it matches the version of the mod. Settings marked "File only" can be changed only in the file, not with `/rebirth config`.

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
| `OutOfLives` | What a player becomes after losing the last life.<br>`Ghost`: Ghost (Flies and watches but touches nothing. Cannot pass through walls)<br>`Spectator`: Spectator (Like a ghost, but passes through walls (the game's spectator mode))<br>`Zombie`: Zombie (Walks the world, with restrictions)<br>`Player`: Normal player (Plays on normally. Only the place and the time limit them)<br>`Ban`: Ban (Cannot join the server) | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | always |
| `Ghost.Visible` | How others see it.<br>`Nobody`: Not at all<br>`Wisp`: Wisp (A floating ball of light. You cannot tell who it is)<br>`WispAndEcho`: Wisp and echo (A wisp, and for a player holding a temporal gear: a rippling silhouette with a name) | `Nobody`, `Wisp`, `WispAndEcho` | `WispAndEcho` | OutOfLives is Ghost |
| `Zombie.CanUseItems` | Can use items. Without this it uses nothing in hand, picks nothing up and opens no chests. It can only hit with bare hands. | `true`, `false` | `false` | OutOfLives is Zombie |
| `Zombie.Glow` | Looks like a zombie. Tinted body and a glow, visible to everyone. | `true`, `false` | `true` | OutOfLives is Zombie |

### Where they stay

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Place.At` | Where the player stays.<br>`Body`: Place of death<br>`Spawn`: Spawn point (Where the player usually respawns)<br>`Fixed`: Marked place (One for everyone, marked in game)<br>`Zone`: Zone (An area made of land claims. The player cannot leave it; others may enter) | `Body`, `Spawn`, `Fixed`, `Zone` | `Body` | OutOfLives is Ghost / Spectator / Zombie / Player |
| `Place.Radius` | How far they can go (blocks). Not used by Zone.<br>`0` = no limit. | whole number 0…10000; `0` = no limit | `24` | OutOfLives is Ghost / Spectator / Zombie / Player; Place.At is Body / Spawn / Fixed |
| `Place.Group` | Group whose claims form the zone. One word. The player does not have to belong to it. Only for Zone. | one word, up to 40 characters | `afterlife` | OutOfLives is Ghost / Spectator / Zombie / Player; Place.At is Zone |
| `Place.Access` | What they may do in the zone. Only for Zone. Zombie restrictions still apply.<br>`Traverse`: Only be there<br>`Use`: Use things (Doors, chests and other blocks, no building)<br>`All`: Build and break | `Traverse`, `Use`, `All` | `All` | OutOfLives is Zombie / Player; Place.At is Zone |

### For how long

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Time.Duration` | For how long. Real time, not game time. It also runs while the player is offline. For example "12h", "7d", "next day 06:00" or "forever". | `"12h"`, `"7d"`, `"next day 06:00"`, `"forever"` | `next day 06:00` | always |
| `Time.ShowTimer` | Timer on screen. The player always sees at the top of the screen how long until they return. | `true`, `false` | `true` | OutOfLives is Ghost / Spectator / Zombie / Player; Time.Duration is not forever |

### Return

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Return.At` | Where they come back. When the time is up or an admin brings them back.<br>`Spawn`: Spawn point<br>`Body`: Place of death<br>`Fixed`: Marked place (One for everyone, marked in game) | `Spawn`, `Body`, `Fixed` | `Spawn` | always |
| `Return.Lives` | With how many lives.<br>`-1` = starting lives. | whole number -1…100 (not 0); `-1` = starting lives | `1` | always |
| `Return.DieAtEnd` | Dies just before returning. Items drop by the world's rules, but this death costs no life. Without it they return with everything they have. | `true`, `false` | `false` | OutOfLives is Zombie / Player; Time.Duration is not forever |
| `Return.HealthPercent` | Health on return (%).<br>`-1` = as in the game. Full health. | whole number -1…100 (not 0); `-1` = as in the game | `-1` | always |
| `Return.SatietyPercent` | Satiety on return (%).<br>`-1` = as in the game. The game leaves 50%. | whole number -1…100; `-1` = as in the game | `-1` | always |

### Revival ritual

| Key | What it does | Values | Default | Applies when |
|---|---|---|---|---|
| `Ritual.Where` | Where the ritual works. A normal, living player holds a temporal gear for 3.5 s and brings another back before their time. The gear is used up.<br>`Disabled`: Off (Players cannot bring each other back)<br>`Rift`: At rifts (Rifts must be enabled in the world (they are by default))<br>`NearPlayer`: Next to the player (You have to stand next to the one you revive, and they must be online. The nearest one is revived)<br>`FixedPlace`: At a marked place (Marked in game)<br>`Anywhere`: Anywhere (First /rebirth target &lt;player>. Without it the gear works as usual) | `Disabled`, `Rift`, `NearPlayer`, `FixedPlace`, `Anywhere` | `Rift` | always |
| `Ritual.Range` | How close you have to stand (blocks). For Rift, NearPlayer and FixedPlace. | whole number 1…256 | `8` | Ritual.Where is Rift / NearPlayer / FixedPlace |
| `Ritual.ReviveAt` | Where the revived player appears.<br>`Caster`: Next to the reviver (Can be used as a teleport to a friend)<br>`InPlace`: Where they are (No teleport, at the nearest safe spot on the ground)<br>`Body`: Place of death<br>`Spawn`: Spawn point | `Caster`, `InPlace`, `Body`, `Spawn` | `Caster` | Ritual.Where is Rift / NearPlayer / FixedPlace / Anywhere |
| `Ritual.CooldownHours` | Break before the same player can be revived again (hours).<br>`0` = no break. | number 0…8760; `0` = no break | `0` | Ritual.Where is Rift / NearPlayer / FixedPlace / Anywhere |
| `Ritual.CanLiftBan` | The ritual lifts a ban. | `true`, `false` | `true` | OutOfLives is Ban; Ritual.Where is Rift / FixedPlace / Anywhere |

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
| `Messages.Zombie` | `{player}` | Your last life is spent, yet the body keeps walking. |
| `Messages.Player` | `{player}` | Your last life is spent. For a while, this is where you stay. |
| `Messages.ReturnAt` | `{time}` | You will return to life: {time}. |
| `Messages.NoReturn` | — | Time will not set you free. |
| `Messages.TooFar` | — | Something holds you here. You cannot go any farther. |
| `Messages.Timer` | `{time}` | Back in {time} |
| `Messages.Returned` | `{player}` | You have returned from beyond. |
| `Messages.RevivedRitual` | `{caster}` `{player}` | {caster} offered a temporal gear. You are alive again. |
| `Messages.RevivedAdmin` | `{player}` | An unseen hand pulls you back into the world. |
| `Messages.RitualDone` | `{player}` | The gear shatters. {player} will walk again. |
| `Messages.RitualNobody` | — | Silence. Nobody is waiting to come back. |
| `Messages.RitualChoose` | `{players}` | More than one player is waiting: {players}. Choose with /rebirth target &lt;name>, then offer the gear again. |
| `Messages.RitualCooldown` | `{player}` `{time}` | {player} cannot be called back yet. Try again after: {time}. |
| `Messages.GearLives` | `{count}` `{lives}` | The gear binds you to this place. Lives: +{count}, {lives} in total. |
| `Messages.LivesFull` | `{lives}` | You already have {lives} lives; gears will not give you more. |
| `Messages.AnnounceOut` | `{player}` | {player} has lost their last life. |
| `Messages.AnnounceRitual` | `{caster}` `{player}` | {caster} brought {player} back to life. |
| `Messages.AnnounceReturned` | `{player}` | {player} has returned from beyond. |

<!-- /reference -->

## See also

[Presets](Presets) | [Commands and Permissions](Commands-and-Permissions) | [Messages and Translations](Messages-and-Translations)
