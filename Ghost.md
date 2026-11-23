# Ghost

A ghost flies and watches. It cannot touch anything and cannot pass through walls. It is the default form (`OutOfLives = Ghost`, presets `Classic` and `Rescue`).

![A ghost, seen from inside: flight, a wall, the barrier](images/W6.gif)

## Behavior

A ghost is a player in the game's spectator mode with pass-through turned off. The ghost flies and sees everything. The ghost cannot interact with blocks, items or creatures. Walls stop the ghost. The ghost must stay within its [place](Place-and-Exile). By default the place is a sphere of 24 blocks around the point of death. At the barrier the player's client stops the player, and the player sees `Messages.TooFar`. If a ghost dies inside blocks (sand, suffocation), the mod moves it up to the first free position.

### Who sees it: `Ghost.Visible`

| Value | What other players see |
|---|---|
| `Nobody` | nothing |
| `Wisp` | a floating ball of light with sparks, up to 96 blocks away. Players cannot tell whose ghost it is. |
| `WispAndEcho` (default) | the wisp. A player who **holds a temporal gear in either hand** also sees the echo: a rippling silhouette that bends the world behind it, with the ghost's name. The silhouette is visible within 48 blocks and the name within 24 blocks. |

A wisp, seen by another player:

![A wisp, seen by another player](images/W4.gif)

When a player takes a gear in hand, the wisp becomes an echo. The player then knows whom to revive:

![The wisp becomes an echo](images/W5.gif)

Each player's computer draws the wisp and the echo. If the echo shader does not work on a graphics card, the player sees only the wisp. Nobody sees a spectator.

<!-- settings: OutOfLives, Ghost.Visible -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Ghost.Visible` | `Nobody`, `Wisp`, `WispAndEcho` | `WispAndEcho` | — |
<!-- /settings -->

These settings also affect a ghost: `Place.At`, `Place.Radius`, `Time.Duration`, `Time.ShowTimer`. See [Place and Exile](Place-and-Exile) and [Time and Return](Time-and-Return).

## Edge cases

- A ghost **cannot perform a ritual**. A gear in its hand does nothing. A ritual would end its own penalty.
- The migration of a 0.6.x config sets `Ghost.Visible = Nobody`. The update then does not change what players see.
- A ghost that dies (for example by a command) loses no life and is a ghost again.
- After a relog the ghost stays at its position, if the position is inside the barrier.

## See also

[Spectator](Spectator) | [Rituals](Rituals) | [Place and Exile](Place-and-Exile) | [Afterlife Forms](Afterlife-Forms)
