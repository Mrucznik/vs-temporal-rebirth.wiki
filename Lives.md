# Lives

Every player starts with the world's `playerlives`. The mod adds lives that players earn from temporal gears. The mod subtracts the lives that players lose. It also defines what the loss of the last life means.

![The lives limit from gears](images/W1.gif)

## How lives are counted

**Lives left = the world's `playerlives` + lives from gears or from an admin - deaths since the lives epoch began.** Run `/rebirth lives` to see your lives left. If the world has unlimited lives, the answer is "This world has unlimited lives" and the mod does nothing.

A *lives epoch* starts when a world changes from unlimited to limited lives. The first start of the mod in a world with limited lives also starts an epoch. The mod does not count deaths from before the epoch. Players in an old world therefore do not start with zero lives.

### Earning lives from gears

Hold the right mouse button on a block with a temporal gear for 3.5 seconds. This is the game's "set respawn point" action. The game uses up the gear and moves your spawn point to the block. The mod also adds lives:

| Setting | Meaning |
|---|---|
| `Lives.PerGear` | Lives per gear. `-1` uses the world's `temporalGearRespawnUses`. `0` gives no lives. |
| `Lives.Max` | A player who has this many lives gets no more lives from gears. `-1` = no limit. With a limit, a gear gives only the lives that fit (`Lives.Max` minus lives left). The player gets a message when the limit is reached. |

A gear gives no lives in these cases:

- The player is out of lives.
- The block is a static translocator (the game repairs it).
- The world's `temporalGearRespawnUses` is 0.
- The player used the gear for a [ritual](Rituals).

`Lives.Max` limits **gears only**. Admin `setlives` and `Return.Lives` can give more lives.

### What costs a life: `Lives.Count`

![Being downed takes a life](images/W2.gif)

| Value | Meaning |
|---|---|
| `Deaths` | Every death takes one life. |
| `Downs` | Needs the [Downed](Compatibility#downed) mod. Being downed takes one life. With 3 lives, 3 downs are possible, and the next fatal hit is the last. A death after a down costs no life, and the player respawns. A death without a down costs one life. |
| `DownsFinalDeath` | Needs Downed. Being downed takes one life. A death takes **all** remaining lives. |

![Downs: a bleed-out costs a life, the player respawns](images/W3-downs.gif)

![DownsFinalDeath: a bleed-out with no lives left makes a ghost](images/W3-final.gif)

Without the Downed mod, both `Downs` values work as `Deaths`. The server log shows a warning. The answers to `/rebirth preset`, `/rebirth config` and `/rebirth import` also show a reminder. A change of `Lives.Count` does not change the lives of any player. Being downed while out of lives costs nothing.

With `Downs`, a player who has no lives left but is alive loses the last life at the next down or fatal hit.

<!-- settings: Lives.Count, Lives.PerGear, Lives.Max -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Lives.Count` | `Deaths`, `Downs`, `DownsFinalDeath` | `Deaths` | — |
| `Lives.PerGear` | whole number -1…100; `-1` = world setting | `1` | — |
| `Lives.Max` | whole number -1…1000 (not 0); `-1` = no limit | `-1` | — |
<!-- /settings -->

## The death screen

![Lives on the death screen, and a gear giving a life](images/M3.gif)

The death screen shows the number of lives that the server sent, including the lives from gears. It does not show the game's own count. The screen rebuilds itself if an admin changes your lives while it is open. With `Downs`, the respawn button stays available at 0 lives when the death was not the last one.

## The world's `playerlives`

- `playerlives` is the **starting** number of lives. It is the base of the formula above. Set it with `/worldconfig playerlives <n>` and restart the server.
- A negative value means unlimited lives. The mod then does nothing: gears give no lives, and no player becomes a ghost.
- `Return.Lives = -1` returns a player with `playerlives` lives (at least 1).
- `/rebirth setlives <player> <0-1000>` sets the lives left. See [Commands and Permissions](Commands-and-Permissions).

## Edge cases

- A living player with 0 lives is possible. The next death is the last. `/rebirth setlives <player> 0` creates this state. To take the last life at once, run `/rebirth setlives <player> 0` and then `/entity cmd <player> kill`.
- `/rebirth setlives` with a value above 0 revives a player who is out of lives. The player returns to `Return.At` with that number of lives. If the player has just died the last death and the mod has not yet given the player a form, the command makes the death an ordinary death.
- The server saves lives per player. Lives stay after a logout, a restart or a change of preset. Presets never change the Lives settings.

## See also

[Lifecycle](Lifecycle) | [Compatibility](Compatibility) | [Rituals](Rituals) | [Commands and Permissions](Commands-and-Permissions)
