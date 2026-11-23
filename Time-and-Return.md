# Time and Return

This page describes how long a penalty lasts, what the player sees during the penalty, and how the player returns.

![The end of the penalty: death, and the return](images/W10.gif)

## Time

`Time.Duration` is the length of the penalty. It counts from the moment of death in **real time**, not game time. It continues while the player is offline.

| Format | Example | Meaning |
|---|---|---|
| hours | `"12h"`, `"1.5h"` | The given number of hours (more than 0, at most 10000). |
| days | `"7d"` | The given number of 24-hour days. |
| next day | `"next day 06:00"` | The given time on the next calendar day, by the **server's local clock**. A death at 01:00 ends at 06:00 on the day after, not on the same morning. |
| forever | `"forever"` | No end. Only a ritual or an admin ends the penalty. |

### The timer

![The last seconds of the timer](images/W14.gif)

With `Time.ShowTimer` on, a player in the form Ghost, Spectator, Zombie or Player sees the time left at the top center of the screen. The format is `m:ss`, `h:mm:ss`, or `2d 03:12:45` for days. The text comes from `Messages.Timer` (`{time}`). The server sends the seconds left every few seconds. The client counts down between the messages, so the clock of the player does not matter. The timer is hidden when `Time.Duration` is `forever`. A banned player has no timer. The ban text shows the time.

<!-- settings: Time.Duration, Time.ShowTimer -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Time.Duration` | `"12h"`, `"7d"`, `"next day 06:00"`, `"forever"` | `next day 06:00` | Rescue: `forever`; Exile: `24h`; Timeout: `24h`; Hardcore: `7d` |
| `Time.ShowTimer` | `true`, `false` | `true` | — |
<!-- /settings -->

## Return

The return starts in one of three cases: the time ends, an admin runs `/rebirth revive`, or a ritual works. The player then goes through the **Returning** phase. The mod moves the player to the return point, waits for the land to load, and makes the player mortal again.

| Item | Rule |
|---|---|
| Return point | `Return.At` applies to a return after the time and to an admin revive. The values are `Spawn`, `Body` (the place of death) and `Fixed` (the point from `/rebirth point set return`). A ritual uses `Ritual.ReviveAt` ([Rituals](Rituals)). |
| Lives | `Return.Lives` is the exact number of lives, not an addition. `-1` means the starting lives of the world. `/rebirth setlives` with a number overrides it. |
| Health and satiety | `Return.HealthPercent` and `Return.SatietyPercent` set an exact percentage of the maximum. `-1` keeps the value that the game gives (full health, 50% satiety). |
| Death at the end | `Return.DieAtEnd` applies to a zombie and to a normal player, and not with `forever`. The player dies just before the time ends. The belongings drop by the world's rules. The death costs no life. It applies only when the time ends, not for a ritual or an admin revive. |

<!-- settings: Return.At, Return.Lives, Return.DieAtEnd, Return.HealthPercent, Return.SatietyPercent -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Return.At` | `Spawn`, `Body`, `Fixed` | `Spawn` | Undead: `Spawn` |
| `Return.Lives` | whole number -1…100 (not 0); `-1` = starting lives | `1` | Exile: `-1` |
| `Return.DieAtEnd` | `true`, `false` | `false` | Exile: `true` |
| `Return.HealthPercent` | whole number -1…100 (not 0); `-1` = as in the game | `-1` | — |
| `Return.SatietyPercent` | whole number -1…100; `-1` = as in the game | `-1` | — |
<!-- /settings -->

The player and all other players receive messages: `Messages.Returned` and `Messages.AnnounceReturned` (time), `Messages.RevivedRitual` (ritual), or `Messages.RevivedAdmin` and `Messages.AnnounceReturned` (admin).

## Protection after rising

![Five seconds of protection after rising](images/T10.gif)

A zombie or a normal player who the mod has just put at the place cannot take damage for **5 seconds**. This protection applies at the **start** of the penalty, when the player rises after death. The mod gives no protection after the return. At the same moment the mod makes sure that the player stands on safe ground. A second quick death moves the player to the spawn point ([Place and Exile](Place-and-Exile#edge-cases)).

## Edge cases

- A player keeps the time that the player got at death. A change of `Time.Duration` applies only to later deaths.
- If the time ends while the player is offline, the player returns at the next login. A banned player can then join and returns.
- `Return.DieAtEnd` needs an online, living player when the time ends. An offline player returns without the death.
- On the way back, `/rebirth ghosts` shows the player as "on the way back". The list removes the player after arrival.

## See also

[Lifecycle](Lifecycle) | [Rituals](Rituals) | [Place and Exile](Place-and-Exile) | [Lives](Lives)
