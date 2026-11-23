# Time and Return

How long a player stays out, what they see while they wait, and how they come back.

![The end of the penalty: death, and the return](images/W10.gif)

## Time

`Time.Duration` is the length of the penalty, counted from the moment of death, in **real time** (not game time). It keeps running while the player is offline.

| Format | Example | Meaning |
|---|---|---|
| hours | `"12h"`, `"1.5h"` | that many hours (more than 0, at most 10000) |
| days | `"7d"` | that many 24-hour days |
| next day | `"next day 06:00"` | at that time on the next calendar day, by the **server's local clock**. Dying at 01:00 means 06:00 the day after, not the same morning. |
| forever | `"forever"` | no end: only a ritual or an admin brings the player back |

### The timer

![The last seconds of the timer](images/W14.gif)

With `Time.ShowTimer` on, a player in Ghost, Spectator, Zombie or Player form sees the time left at the top centre of the screen: `m:ss`, `h:mm:ss`, or `2d 03:12:45` for days. The text comes from `Messages.Timer` (`{time}`). The server sends the seconds left every few seconds and the client counts down in between, so the player's own clock does not matter. It is hidden when `Time.Duration` is `forever`. A Ban has no timer: the time shows in the ban text.

<!-- settings: Time.Duration, Time.ShowTimer -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Time.Duration` | `"12h"`, `"7d"`, `"next day 06:00"`, `"forever"` | `next day 06:00` | Rescue: `forever`; Exile: `24h`; Timeout: `24h`; Hardcore: `7d` |
| `Time.ShowTimer` | `true`, `false` | `true` | — |
<!-- /settings -->

## Return

When the time is up, an admin uses `/rebirth revive`, or a ritual works, the player goes through the **Returning** phase: they are moved to the destination, the mod waits for the land to load, and then they become mortal again.

| What | How |
|---|---|
| Destination | `Return.At` for time and admin returns: `Spawn`, `Body` (where they died) or `Fixed` (the point marked with `/rebirth point set return`). A ritual uses `Ritual.ReviveAt` instead ([Rituals](Rituals)). |
| Lives | `Return.Lives`: a number, or `-1` for the world's starting lives. This is the exact count, not an addition. (`/rebirth setlives` with a number overrides it.) |
| Health and satiety | `Return.HealthPercent` and `Return.SatietyPercent` set an exact percentage of the maximum, or `-1` to leave what the game gives (full health, 50% satiety). |
| Death at the end | `Return.DieAtEnd` (zombie and normal player only, not with `forever`): just before the time is up the player dies. Belongings drop by the world's rules, and the death costs no life. Applies only when the time ends, not for rituals and admins. |

<!-- settings: Return.At, Return.Lives, Return.DieAtEnd, Return.HealthPercent, Return.SatietyPercent -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Return.At` | `Spawn`, `Body`, `Fixed` | `Spawn` | Undead: `Spawn` |
| `Return.Lives` | whole number -1…100 (not 0); `-1` = starting lives | `1` | Exile: `-1` |
| `Return.DieAtEnd` | `true`, `false` | `false` | Exile: `true` |
| `Return.HealthPercent` | whole number -1…100 (not 0); `-1` = as in the game | `-1` | — |
| `Return.SatietyPercent` | whole number -1…100; `-1` = as in the game | `-1` | — |
<!-- /settings -->

The player and everybody else are told: `Messages.Returned` and `Messages.AnnounceReturned` (time), `Messages.RevivedRitual` (ritual) or `Messages.RevivedAdmin` and `Messages.AnnounceReturned` (admin).

## Protection after rising

![Five seconds of protection after rising](images/T10.gif)

A zombie or a normal player who has just been put at their place cannot be hurt for **5 seconds**. This is protection at the **start** of the penalty, when they rise out of death; the mod does not give protection after the return. The same moment also makes sure they stand on safe ground, and a second quick death moves them to the spawn point ([Place and Exile](Place-and-Exile#edge-cases)).

## Edge cases

- Players keep the time they were given at death: changing `Time.Duration` later only affects later deaths.
- If the time ends while the player is offline, they return at their next login (or, if banned, may join and return then).
- `Return.DieAtEnd` needs the player online and alive when the time ends; an offline player comes back without the death.
- On the way back a player shows in `/rebirth ghosts` as "on the way back"; once they arrive they are removed from the list.

## See also

[Lifecycle](Lifecycle) | [Rituals](Rituals) | [Place and Exile](Place-and-Exile) | [Lives](Lives)
