# Lives

Everyone starts with the world's `playerlives`. The mod adds lives earned from temporal gears and subtracts what you lose, and decides what the last loss means.

![The lives limit from gears](images/W1.gif)

## How it works

**Lives left = the world's `playerlives` + lives earned from gears or granted by an admin - deaths counted since the lives epoch began.** Check yours with `/rebirth lives`. If the world has unlimited lives the answer is "This world has unlimited lives" and the mod does nothing.

A *lives epoch* starts when a world goes from unlimited to limited lives (this includes the first start with the mod on a limited world). Deaths from before are not counted, so an old world does not start everyone at zero.

### Earning lives from gears

Hold right mouse button with a temporal gear on a block for 3.5 seconds. This is the game's own "set respawn point" action: the gear is used up as usual, your spawn point moves there, and the mod adds lives:

| Setting | Meaning |
|---|---|
| `Lives.PerGear` | Lives per gear. `-1` takes the world's `temporalGearRespawnUses`. `0` gives nothing. |
| `Lives.Max` | No more gears give lives to someone who already has this many. `-1` = no limit. With a limit, a gear gives only what fits (`Lives.Max` minus lives left) and you are told when you are full. |

Gears give nothing in these cases: the player is out of lives; the block is a static translocator (the game repairs it instead); the world's `temporalGearRespawnUses` is 0; the gear was used as a [ritual](Rituals).

`Lives.Max` limits **gears only**. Admin `setlives` and `Return.Lives` can give more.

### What costs a life: `Lives.Count`

![Being downed takes a life](images/W2.gif)

| Value | Meaning |
|---|---|
| `Deaths` | Every death takes one life. |
| `Downs` | Needs the [Downed](Compatibility#downed) mod. Being downed takes a life. 3 lives = 3 downs, and the next fatal hit is the last. A death after a down costs nothing more (the player respawns). A death without a down also costs a life. |
| `DownsFinalDeath` | Needs Downed. Being downed takes a life, but an actual death takes **all** remaining lives. |

![Bleeding out: Downs and DownsFinalDeath](images/W3.gif)

Without the Downed mod both `Downs` modes fall back to `Deaths`, the server log warns, and `/rebirth preset`, `/rebirth config` and `/rebirth import` remind you. Changing `Lives.Count` keeps everyone's lives. Being downed while already out of lives costs nothing.

With `Downs` and no lives left, the next down or fatal hit is the last one: the player loses the last life immediately.

<!-- settings: Lives.Count, Lives.PerGear, Lives.Max -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Lives.Count` | `Deaths`, `Downs`, `DownsFinalDeath` | `Deaths` | — |
| `Lives.PerGear` | whole number -1…100; `-1` = world setting | `1` | — |
| `Lives.Max` | whole number -1…1000 (not 0); `-1` = no limit | `-1` | — |
<!-- /settings -->

## The death screen

![Lives on the death screen, and a gear giving a life](images/M3.gif)

The death screen shows the number of lives the server synced (earned lives included), not the game's own count, and rebuilds itself if an admin changes your lives while it is open. With `Downs` the respawn button stays available at 0 lives when the death was not the last one.

## Interaction with the world's `playerlives`

- `playerlives` is the **starting** number and the base of the formula above. Set it with `/worldconfig playerlives <n>` and restart.
- A negative value means unlimited: the mod stands aside completely (gears do not give lives, nobody becomes a ghost).
- `Return.Lives = -1` returns a player with `playerlives` lives (at least 1).
- `/rebirth setlives <player> <0-1000>` sets lives left exactly. See [Commands and Permissions](Commands-and-Permissions).

## Edge cases

- A player at 0 lives who is still alive is allowed: the next death is the last. `/rebirth setlives <player> 0` creates this state; to take the last life at once, then kill the player (`/entity cmd <player> kill`).
- `/rebirth setlives` with more than 0 on a player who is out of lives brings them back (to `Return.At`) with that many lives. On a player who has just died the last death (not yet turned into anything) it turns the death into an ordinary one.
- Lives are stored per player and survive logouts, restarts and preset changes (presets never touch the Lives section).

## See also

[Lifecycle](Lifecycle) | [Compatibility](Compatibility) | [Rituals](Rituals) | [Commands and Permissions](Commands-and-Permissions)
