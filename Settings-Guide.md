
This page is for server admins. It explains what each group of settings does. The [Configuration](Configuration#full-reference) page has the full list. [Presets](Presets) set most of these values for you. For the player's view, start at [What happens when you die](What-Happens-When-You-Die).

## When a change applies

- The mod **freezes** these settings for each player at the moment of death: `OutOfLives`, `Ghost.*`, `Drifter.*`, `Exile.*`, `Place.*`, `Time.*` and `Return.*`. A change does not affect players who are already out of lives. To end their penalty, use `/rebirth revive <player>`.
- The mod reads the settings for lives, ritual, administration and messages at the time of use.
- A change of preset keeps the Lives, Admin and Messages settings.

## Phases of a penalty

The server saves the phase of each player with the world. A logout, a crash or a restart does not lose it. The phase names are internal. Players do not see them.

| Phase | What happens |
|---|---|
| **Dying** | The mod counts the death that used the last life. About 1.5 seconds later the mod revives the player and gives the player the form that the settings define. The game's death screen would open at 2.5 seconds, so the mod acts first. `Messages.AnnounceOut` goes to everyone. |
| **Serving** | The player has the form and stays in the place. The clock runs in real time, also while the player is offline (unless `Time.Offline` is off). A ritual or an admin can end the phase early. |
| **Returning** | The mod moves the player to the return point. It waits until the land there is loaded. Then the player is mortal again, with `Return.Lives` lives and the set health and satiety. The mod removes the player from the list of players out of lives. |

| Phase | Logout | Login |
|---|---|---|
| **Dying** | The mod gives the player the form at the next login. A banned player is refused at login. The ban counts from the moment of death. | The player gets the form that the settings define. |
| **Serving** | The time keeps running. | The mod restores the state of the player. If the player was traveling to the place, died, or is outside the barrier, the mod moves the player to the start place again. If the time ended while the player was offline, the return starts at once. |
| **Serving, banned** | The player is already disconnected. | The server refuses the player and shows `Messages.Ban` until the time ends. A ritual or an admin can lift the ban. The player then returns at the next login. |
| **Returning** | The mod saves the return. | The mod continues the return. The player arrives at the return point. |

If a ritual or an admin revives a player **while the player is offline**, the mod moves the player to the return point at the next login.

## Lives

<!-- settings: Lives.Count, Lives.PerGear, Lives.Max -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Lives.Count` | `Deaths`, `Downs`, `DownsFinalDeath` | `Deaths` | — |
| `Lives.PerGear` | whole number -1…100; `-1` = world setting | `1` | — |
| `Lives.Max` | whole number -1…1000 (not 0); `-1` = no limit | `-1` | — |
<!-- /settings -->

- `Lives.Count` sets what costs a life:

| Value | Meaning |
|---|---|
| `Deaths` | Every death takes one life. |
| `Downs` | Needs the [Downed](Compatibility#downed) mod. Being downed takes one life. With 3 lives, 3 downs are possible, and the next fatal hit is the last. A death after a down costs no life, and the player respawns. A death without a down costs one life. |
| `DownsFinalDeath` | Needs Downed. Being downed takes one life. A death takes **all** remaining lives. |

- Without the Downed mod, both `Downs` values work as `Deaths`. The server log shows a warning. The answers to `/rebirth preset`, `config` and `import` show a reminder.
- A change of `Lives.Count` does not change the lives of any player.
- Being downed while out of lives costs nothing.
- **Lives left = the world's `playerlives` + lives from gears or from an admin - deaths since the lives epoch began.** A *lives epoch* starts when a world changes from unlimited to limited lives. The first start of the mod in a world with limited lives also starts an epoch. The mod does not count deaths from before the epoch.
- `Lives.PerGear = -1` uses the world's `temporalGearRespawnUses`. `0` gives no lives.
- `Lives.Max` limits **gears only**. A gear gives only the lives that fit (`Lives.Max` minus lives left). Admin `setlives` and `Return.Lives` can give more lives.
- A gear gives no lives if the player is out of lives, if the block is a static translocator, if `temporalGearRespawnUses` is 0, or if the gear was used as a ritual.
- A negative `playerlives` means unlimited lives. The mod then does nothing.
- `Return.Lives = -1` returns a player with `playerlives` lives (at least 1).
- With `Downs`, the respawn button of the death screen stays available at 0 lives when the death was not the last one.
- `/rebirth setlives <player> 0` creates a living player with 0 lives. To take the last life at once, run it and then `/entity cmd <player> kill`.
- `/rebirth setlives` with a value above 0 revives a player who is out of lives. The player returns to `Return.At` with that number of lives. If the player has just died the last death and the mod has not yet given the player a form, the command makes the death an ordinary death.
- The server saves lives per player. Lives stay after a logout, a restart or a change of preset.

## Forms

`OutOfLives` sets the form.

| Form | Game mode | Movement | Interaction with the world | Visible to others |
|---|---|---|---|---|
| `Ghost` | spectator, **no** pass-through | flies | none | a wisp. A player who holds a temporal gear also sees an echo (`Ghost.Visible`). |
| `Spectator` | spectator, pass-through blocks | flies through walls | none | no |
| `Drifter` | survival | walks | limited by `Drifter.Can...`; by default bare-handed attacks and thrown stones | a drifter by default (`Drifter.Look`) |
| `Exile` | survival | walks | full, unless `Exile.Can...` limits it (in a zone: also as `Place.Access` says) | as a normal player |
| `Ban` | none, the player is kicked | cannot join | none | no |

<!-- settings: OutOfLives -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Drifter`, `Exile`, `Ban` | `Ghost` | Drifter: `Drifter`; Afterlife: `Exile`; Timeout: `Ban`; Hardcore: `Ban` |
<!-- /settings -->

Each form has a message: `Messages.Ghost`, `Messages.Spectator`, `Messages.Drifter`, `Messages.Exile`, `Messages.Ban`. See [Messages and Translations](Messages-and-Translations).

### Ghost and spectator

A ghost is a player in the game's spectator mode with pass-through turned off. A spectator has pass-through turned on. Every second the server turns pass-through on again for a spectator, in case the client turns it off. If a ghost dies inside blocks, the mod moves it up to the first free position.

`Ghost.Visible` sets what other players see:

| Value | What other players see |
|---|---|
| `Nobody` | nothing |
| `Wisp` | a floating ball of light with sparks, up to 96 blocks away |
| `WispAndEcho` (default) | the wisp. A player who holds a temporal gear in either hand also sees the echo, with the ghost's name. The silhouette is visible within 48 blocks and the name within 24 blocks. |

Each player's computer draws the wisp and the echo. If the echo shader does not work on a graphics card, the player sees only the wisp. Nobody sees a spectator, so `Ghost.Visible` does not apply to spectators. The migration of a 0.6.x config sets `Ghost.Visible = Nobody` and `GhostNoClip: true` becomes `Spectator`.

<!-- settings: OutOfLives, Ghost.Visible -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Drifter`, `Exile`, `Ban` | `Ghost` | Drifter: `Drifter`; Afterlife: `Exile`; Timeout: `Ban`; Hardcore: `Ban` |
| `Ghost.Visible` | `Nobody`, `Wisp`, `WispAndEcho` | `WispAndEcho` | — |
<!-- /settings -->

### Drifter

Six switches decide what a drifter may still do:

| Key | When it is `false`, the player cannot |
|---|---|
| `...CanUseItems` | use an item in the hand: weapons, tools, food, throwing, the temporal gear. Dropping an item is always allowed. |
| `...CanBuild` | place or break blocks |
| `...CanUseBlocks` | use blocks: doors, chests, ovens and other blocks that open or are worked |
| `...CanTouchCreatures` | right-click creatures: riding, feeding, milking, trading |
| `...CanPickUp` | pick up items from the ground |
| `...CanHit` | hit players or creatures. With items allowed this also stops weapons. |

By default a drifter has every switch off except `Drifter.CanHit`: it fights bare-handed and nothing else. An attack with an item in the hand is refused when items are not allowed. The player's own game does not even swing what the server would refuse, and shows a message. `Drifter.Look` picks the body: `Drifter` (the game's surface drifter; sneaking crawls), `Zombie` (the player's own body tinted pale green, with a glow) or `Normal`. `Drifter.CanThrow`: the zombie gets loose stones of the rock where it died in a free hotbar slot, one every 3 seconds, up to 5, and throws them as any player does; they count as an empty hand for the limits, thrown ones do not stay on the ground, and they leave the inventory when the zombie comes back. `Drifter.Unstable`: the player sees the world as at zero temporal stability, but loses no health to it and draws no drifters closer. `Drifter.DriftersIgnore`: hostile drifters do not attack it, and do not flee from it by day either. In a zone, `Place.Access` can allow use or building, but the form's limits still apply.

<!-- settings: OutOfLives, Drifter.* -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Drifter`, `Exile`, `Ban` | `Ghost` | Drifter: `Drifter`; Afterlife: `Exile`; Timeout: `Ban`; Hardcore: `Ban` |
| `Drifter.CanUseItems` | `true`, `false` | `false` | — |
| `Drifter.CanBuild` | `true`, `false` | `false` | — |
| `Drifter.CanUseBlocks` | `true`, `false` | `false` | — |
| `Drifter.CanTouchCreatures` | `true`, `false` | `false` | — |
| `Drifter.CanPickUp` | `true`, `false` | `false` | — |
| `Drifter.CanHit` | `true`, `false` | `true` | — |
| `Drifter.Look` | `Drifter`, `Zombie`, `Normal` | `Drifter` | Drifter: `Drifter` |
| `Drifter.CanThrow` | `true`, `false` | `true` | — |
| `Drifter.Unstable` | `true`, `false` | `true` | — |
| `Drifter.DriftersIgnore` | `true`, `false` | `true` | — |
<!-- /settings -->

A death as a drifter or as an exile costs no life and does not end the penalty. The mod gives the same form again. If the death occurs within 60 seconds after the player was put at the place and `Place.At` is `Body`, the mod moves the player to the spawn point. For 5 seconds after the player rises, nothing can hurt the player. The mod gives no protection after the return. `Return.DieAtEnd` makes a zombie or a normal player die just before the time ends.

### Ban

The server disconnects the player a moment after the last life is lost and shows `Messages.Ban`. The text can contain `{time}` and `{player}`. The server refuses a join with the same text until the time ends. With `Time.Duration = forever` the player sees "You are out of lives. Only a ritual or an admin can bring you back." If you set your own `Messages.Ban`, the server replaces `{time}` with `-`. The player returns at the next login after the time ends.

A ritual can lift a ban if `Ritual.CanLiftBan` is on and `Ritual.Where` is `Rift`, `FixedPlace` or `Anywhere`. The banned player can be offline. With `NearPlayer` a ritual cannot lift a ban. An admin can use `/rebirth revive <player>`.

<!-- settings: OutOfLives, Ritual.CanLiftBan, Messages.Ban -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Drifter`, `Exile`, `Ban` | `Ghost` | Drifter: `Drifter`; Afterlife: `Exile`; Timeout: `Ban`; Hardcore: `Ban` |
| `Ritual.CanLiftBan` | `true`, `false` | `true` | — |
| `Messages.Ban` | text, up to 300 characters | `""` (the mod's own text) | — |
<!-- /settings -->

The `Place.*` settings, the timer and `Return.DieAtEnd` have no effect on a ban. If your own `Messages.Ban` has no `{time}`, the player does not see when the ban ends. The web configurator shows a warning. Only an admin or the server console can end a `Hardcore` ban early. If the join patch fails after a game update, banned players can join again. The server log reports the failure.

### Exile

The mod makes the player a survival player and moves the player to the place. By default a player in this form has no limits. The six switches of the drifter also exist with the prefix `Exile.`, all on by default ([Drifter](#drifter) lists what each one stops). Switch some off to give exiles part of a drifter's limits, for example no building (`Exile.CanBuild = false`) or no weapons (`Exile.CanUseItems = false`). The look does not change. In a zone, `Place.Access` sets what the player can do: `Traverse` (stay only), `Use` (use blocks) or `All` (build and break). The `Afterlife` preset uses this form with `Return.DieAtEnd`: the player dies just before the time ends. The belongings drop by the world's rules. The death costs no life. A player with no distance limit and no zone can leave the place. The `Afterlife` preset sets `Place.Radius = 128` to prevent this.

<!-- settings: OutOfLives, Exile.*, Place.Access, Return.DieAtEnd -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Drifter`, `Exile`, `Ban` | `Ghost` | Drifter: `Drifter`; Afterlife: `Exile`; Timeout: `Ban`; Hardcore: `Ban` |
| `Exile.CanUseItems` | `true`, `false` | `true` | — |
| `Exile.CanBuild` | `true`, `false` | `true` | — |
| `Exile.CanUseBlocks` | `true`, `false` | `true` | — |
| `Exile.CanTouchCreatures` | `true`, `false` | `true` | — |
| `Exile.CanPickUp` | `true`, `false` | `true` | — |
| `Exile.CanHit` | `true`, `false` | `true` | — |
| `Place.Access` | `Traverse`, `Use`, `All` | `All` | — |
| `Return.DieAtEnd` | `true`, `false` | `false` | Afterlife: `true` |
<!-- /settings -->

## Place and zones

The place is the area where a player out of lives must stay. `Place.*` applies to the forms Ghost, Spectator, Drifter and Exile. A banned player has no place.

`Place.At` selects the **start place**. The mod puts the player there when the player loses the last life:

| Value | Start place |
|---|---|
| `Body` | The place of death. The mod lifts a ghost out of blocks. The mod puts a walking player on safe ground nearby. If there is none (sea, lava), the player goes to the spawn point. A walking player who dies again within 15 seconds of getting up also goes to the spawn point: the place counts as deadly, and the player's place moves there. |
| `Spawn` | The spawn point of the player. |
| `Fixed` | The place that an admin marks with `/rebirth point set start`. It is the same for all players. If no place is marked, the server log shows a message and the player stays where the player died. |
| `Zone` | An area made of land claims. See below. |

`Place.Radius` sets how far from the start place the player can go. The area is a sphere around the start place. The unit is blocks. `0` means no limit. `Place.Radius` does not apply to `Zone`.


The barrier is the boundary of the place. The player's own client stops the player at the barrier. The server checks every second. It moves back a player who is more than 8 blocks outside the barrier (for example after an admin teleport or lag). In a sphere, a walking player returns to the last position inside. A ghost lands on the barrier at the point where it was heading. From a very large distance, it lands at the center. In a zone, a player with no known position inside (for example after a restart) is moved back to the zone. `Messages.TooFar` tells the player the reason. The message appears at most every 15 seconds.

<!-- settings: Place.At, Place.Radius -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Place.At` | `Body`, `Spawn`, `Fixed`, `Zone` | `Body` | Afterlife: `Fixed` |
| `Place.Radius` | whole number 0…10000; `0` = no limit | `24` | Drifter: `0`; Afterlife: `128`; DontStarve: `0` |
<!-- /settings -->

### Marked places

An admin marks places with these commands:

- `/rebirth point set <start|return|ritual|self|offer>` marks the place where you stand. A player must run it. The console cannot.
- `/rebirth point clear <name>` removes a marked place.
- `/rebirth point show` lists the marked places; a rite place that is not marked shows the one it uses.

| Marked place | Used by |
|---|---|
| `start` | `Place.At = Fixed`. In a `Zone`, it is the preferred start place. |
| `return` | `Return.At = Fixed` |
| `ritual` | `Ritual.Where = FixedPlace` |
| `self` | `Ritual.Self = FixedPlace` (unmarked: uses `ritual`, then `offer`) |
| `offer` | `Ritual.Offer = FixedPlace` (unmarked: uses `ritual`, then `self`) |

Setting and clearing need the `Admin.AllowPoints` switch and the `temporalrebirth.points` privilege. See [Commands and Permissions](Commands-and-Permissions). If a setting needs a marked place that does not exist, the answer to `/rebirth preset`, `config` or `import` says so.

### Zones from land claims

With `Place.At = Zone`, the zone is the sum of all land claims that are shared with the player group `Place.Group` (default `afterlife`). The claims define only the shape. Other players can enter the zone and keep their normal claim rights. Players who are out of lives must stay in the zone. They get the rights that `Place.Access` sets:

| `Place.Access` | The player in the zone can |
|---|---|
| `Traverse` | stay in the zone only |
| `Use` | use doors, chests and other blocks, but not build |
| `All` (default) | build and break |

The drifter limits also apply. `Place.Access` applies to Drifter and Exile.


To create a zone, run these commands. The configurator writes them for your group name. Stand in opposite corners for `start` and `end`:

```
/group create afterlife
/land claim new
/land claim start
/land claim end
/land claim fullheight
/land claim add
/land claim grantgroup afterlife traverse
/land claim save afterlife
```

- The player starts at the marked `start` place if it is inside the zone. If it is not, the player starts at the place of death if that is inside the zone. Otherwise the player starts at the nearest point of the zone. Mark a `start` place inside the zone.
- **If no claim is shared with the group, the mod holds nobody.** The server log shows a message. The configurator and the command answers show a warning.
- A zone is a box. The client stops players smoothly at its edge. The client does not draw a barrier for zones yet.
- If an admin changes the land claims so that a player is outside the zone, the mod moves the player to the nearest point of the zone.
- The server role limits the size of a claim.

<!-- settings: Place.Group, Place.Access -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Place.Group` | one word, up to 40 characters | `afterlife` | — |
| `Place.Access` | `Traverse`, `Use`, `All` | `All` | — |
<!-- /settings -->

## Time and return

`Time.Duration` is the length of the penalty. It counts from the moment of death in **real time**. It continues while the player is offline.

With `Time.Offline` off, only the time the player spends online counts: 12h means 12 hours in the game. With "next day 06:00" the length is the time from the death to that hour. A ban always counts real time, because a banned player cannot be online.

| Format | Example | Meaning |
|---|---|---|
| hours | `"12h"`, `"1.5h"` | The given number of hours (more than 0, at most 10000). |
| days | `"7d"` | The given number of 24-hour days. |
| next day | `"next day 06:00"` | The given time on the next calendar day, by the **server's local clock**. A death at 01:00 ends at 06:00 on the day after. |
| forever | `"forever"` | No end. Only a ritual or an admin ends the penalty. |

With `Time.ShowTimer` on, a player in the form Ghost, Spectator, Drifter or Exile sees the time left at the top center of the screen. The text comes from `Messages.Timer` (`{time}`). The server sends the seconds left every few seconds. The client counts down between the messages. The timer is hidden when `Time.Duration` is `forever`. A banned player has no timer.

<!-- settings: Time.Duration, Time.ShowTimer -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Time.Duration` | `"12h"`, `"0.5h"`, `"7d"`, `"next day 06:00"`, `"forever"` | `next day 06:00` | Rift: `forever`; Drifter: `0.5h`; Afterlife: `24h`; Timeout: `24h`; DontStarve: `forever`; Hardcore: `7d` |
| `Time.ShowTimer` | `true`, `false` | `true` | — |
<!-- /settings -->

The return starts when the time ends, when an admin runs `/rebirth revive`, or when a ritual works. The mod moves the player to the return point, waits for the land to load, and makes the player mortal again.

| Item | Rule |
|---|---|
| Return point | `Return.At` applies to a return after the time and to an admin revive. The values are `Spawn`, `Body` (the place of death) and `Fixed` (the point from `/rebirth point set return`). A ritual uses `Ritual.ReviveAt`. |
| Lives | `Return.Lives` is the exact number of lives, not an addition. `-1` means the starting lives of the world. `/rebirth setlives` with a number overrides it. |
| Health and satiety | `Return.HealthPercent` and `Return.SatietyPercent` set an exact percentage of the maximum. `-1` keeps the value that the game gives (full health, 50% satiety). |
| Death at the end | `Return.DieAtEnd` applies to a drifter and to an exile, and not with `forever`. The player dies just before the time ends. The belongings drop by the world's rules. The death costs no life. It applies only when the time ends, not for a ritual or an admin revive. It needs an online, living player. An offline player returns without the death. |

<!-- settings: Return.At, Return.Lives, Return.DieAtEnd, Return.HealthPercent, Return.SatietyPercent -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Return.At` | `Spawn`, `Body`, `Fixed` | `Spawn` | Drifter: `Spawn` |
| `Return.Lives` | whole number -1…100 (not 0); `-1` = starting lives | `1` | Afterlife: `-1` |
| `Return.DieAtEnd` | `true`, `false` | `false` | Afterlife: `true` |
| `Return.HealthPercent` | whole number -1…100 (not 0); `-1` = as in the game | `-1` | — |
| `Return.SatietyPercent` | whole number -1…100; `-1` = as in the game | `-1` | — |
<!-- /settings -->

Messages for the return: `Messages.Returned` and `Messages.AnnounceReturned` (time), `Messages.RevivedRitual` (ritual), or `Messages.RevivedAdmin` and `Messages.AnnounceReturned` (admin). If the time ends while the player is offline, the player returns at the next login. On the way back, `/rebirth ghosts` shows the player as "on the way back".

## Rituals

`Ritual.Where` sets where rituals work:

| Value | Where the caster stands | Who returns |
|---|---|---|
| `Disabled` | Rituals are off. | Nobody. |
| `Rift` | Within `Ritual.Range` blocks of an active temporal rift. Rifts must be on in the world. They are on by default. | The waiting player. If only one player waits, the choice is automatic. Otherwise the caster chooses in a window. |
| `NearPlayer` | Within `Ritual.Range` blocks of the player. The player must be online. | The ghost the caster looks at (the hold can start in the air, at the wisp). With several in range and none looked at, the caster chooses in a window. If nobody is in range, the gear works as usual. |
| `FixedPlace` | Within `Ritual.Range` blocks of the place that `/rebirth point set ritual` marked. | Same as `Rift`. |
| `Anywhere` | Anywhere. | The caster chooses in a window, which also offers to set the spawn point instead. `/rebirth target <player>` chooses in advance. |

- The caster must be a living player in survival or creative mode, not out of lives and not downed.
- If the ritual fails, the mod keeps the gear and does not change the spawn point.
- With `Rift`, only active rifts count. If nobody waits at a ritual place, the caster gets `Messages.RitualNobody`.
- While the caster holds a gear, the hint at the bottom of the screen says "Perform the ritual (N waiting)", or why a ritual is not possible here (too far, cooldown, nobody can be brought back). When nobody waits at all, the gear keeps its vanilla hint and action.
- During the 3.5 s hold of a real ritual the caster hears a rising sound and sees rust-coloured particles and a progress bar. A ritual that the server would refuse does not start; the gear stays and the caster gets the reason.
- If more than one player can be brought back, a window lists them with name, form, time left and online state. The gear is used up only when the caster picks a player. Closing the window, walking away, dying or waiting about 30 s keeps the gear. The server checks everything again after the pick.
- `/rebirth target <player>` chooses in advance and skips the window. The mod forgets the choice after the ritual, after the penalty of the player ends, and after a server restart.
- `Messages.RitualChoose` is no longer sent: the window replaced it.
- Candidates are players who are out of lives and online, and banned players (also offline) if `Ritual.CanLiftBan` is on.
- `Ritual.ReviveAt` sets where the revived player appears: `Caster` (two blocks from the caster, in the direction of the block that the caster used the gear on; on free ground, never inside the caster), `InPlace` (where the player is now, at the nearest safe point on the ground; no teleport), `Body` (the place of death) or `Spawn` (the spawn point of the player). For a banned or offline player this happens at the next login.
- `Ritual.CooldownHours` is the break before a ritual can revive **the same player** again. `0` means no break. `Messages.RitualCooldown` shows when the caster can try again. Rituals from before the break was switched on do not count.
- `Ritual.NeedsGear` (on by default): switched off, a living player can also bring someone back **without a gear**, wherever `Ritual.Where` lets a ritual work: hold the right mouse button with an empty hand (or anything but a gear). A line under the crosshair says when this is possible. The gear still works too.
- `Ritual.HealthCost` (`0` = free): what coming back without a gear costs the revived player, in **maximum health for good**: revived by a bare hand, or coming back alone (`Ritual.Self`). The game keeps the loss like a trait of the character, also after a relog or a restart. Banned players are not in the world to pay, so for them the bare hand works only when it is free.
- `Ritual.GearPaysHealth` (off by default): a ritual with a gear costs the same health too; the gear is then an extra condition, not a stand-in. Whoever has too little health left still comes back by a gear, for free.
- `Ritual.HealthMin`: coming back for health must leave at least this much maximum health. Whoever would drop below it comes back only by a ritual with a gear.
- `Ritual.Self`: a player out of lives (not banned) who stays for 5 seconds in an active rift (`Rift`) or at the marked place (`FixedPlace`) comes back to life there, with a progress bar. It costs `Ritual.HealthCost`; with too little health left it does not work and the player is told so.
- `Ritual.Offer`: where a temporal gear **gives lost health back**, as much as one return takes, while the player has any to get back and nobody is waiting to be revived there: looking at an active rift (`Rift`, the default), at the marked place (`FixedPlace`), or anywhere (`Anywhere`: the gear opens a choice between health and setting the spawn point), or nowhere (`Disabled`).
- Marked places for rites: `/rebirth point set ritual`, `self` and `offer`. One that is not marked uses another that is (in that order), so one marked place serves all three; `/rebirth point show` says which.
- The revived player gets `Return.Lives`, `Return.HealthPercent` and `Return.SatietyPercent`.
- Warning: `Caster` works as a teleport to a friend. A friend who is out of lives can be brought to the caster from any place. The `Rift` and `Timeout` presets use it. To prevent this, use `InPlace`, `Body` or `Spawn`, and set a cooldown.
- Related messages: `Messages.RitualDone`, `Messages.RitualNobody`, `Messages.RitualChoose`, `Messages.RitualCooldown`, `Messages.RevivedRitual`, `Messages.AnnounceRitual`.

<!-- settings: Ritual.Where, Ritual.Range, Ritual.ReviveAt, Ritual.CooldownHours, Ritual.CanLiftBan, Ritual.NeedsGear, Ritual.HealthCost, Ritual.GearPaysHealth, Ritual.HealthMin, Ritual.Self, Ritual.Offer -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Ritual.Where` | `Disabled`, `Rift`, `NearPlayer`, `FixedPlace`, `Anywhere` | `NearPlayer` | Rift: `Rift`; Drifter: `NearPlayer`; Afterlife: `Disabled`; Timeout: `Rift`; DontStarve: `NearPlayer`; Hardcore: `Disabled` |
| `Ritual.Range` | whole number 1…256 | `8` | — |
| `Ritual.ReviveAt` | `Caster`, `InPlace`, `Body`, `Spawn` | `InPlace` | Rift: `Caster`; Drifter: `InPlace`; Timeout: `Caster`; DontStarve: `InPlace` |
| `Ritual.CooldownHours` | number 0…8760; `0` = no break | `0` | — |
| `Ritual.CanLiftBan` | `true`, `false` | `true` | — |
| `Ritual.NeedsGear` | `true`, `false` | `true` | — |
| `Ritual.HealthCost` | whole number 0…50; `0` = free | `0` | Drifter: `2`; DontStarve: `2` |
| `Ritual.GearPaysHealth` | `true`, `false` | `false` | — |
| `Ritual.HealthMin` | whole number 1…50 | `5` | — |
| `Ritual.Self` | `Disabled`, `Rift`, `FixedPlace` | `Disabled` | Drifter: `Rift`; DontStarve: `Rift` |
| `Ritual.Offer` | `Disabled`, `Rift`, `FixedPlace`, `Anywhere` | `Rift` | — |
<!-- /settings -->

## Other rules

- If an admin sets `playerlives` back to unlimited, the mod releases all waiting players. The mod does the same when it disables itself after a game update. See [Compatibility](Compatibility#game-updates).
- The mod treats entries from 0.6.x in a savegame as players in the Serving phase. They use the settings that were active at the first start of the new version.
- Being downed while out of lives costs nothing and does not free the player. See [Compatibility](Compatibility#downed).
