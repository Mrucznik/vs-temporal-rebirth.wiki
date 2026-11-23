# Ghost

A ghost flies and watches but touches nothing, and cannot pass through walls. It is the default form (`OutOfLives = Ghost`, presets `Classic` and `Rescue`).

![A ghost, seen from inside: flight, a wall, the leash](images/W6.gif)

## How it works

A ghost is a player in the game's spectator mode with pass-through turned off. It can fly freely and look at everything, but it cannot interact with blocks, items or creatures, and walls stop it. It stays within the limits of its [place](Place-and-Exile): by default 24 blocks around where it died. At the edge the player's own client stops them, and they see `Messages.TooFar`. If a ghost died inside blocks (sand, suffocation), it is lifted to the first free spot above.

### Who sees it: `Ghost.Visible`

| Value | What other players see |
|---|---|
| `Nobody` | nothing |
| `Wisp` | a floating ball of light with sparks, up to 96 blocks away. Nobody can tell who it is. |
| `WispAndEcho` (default) | the wisp, and for a player **holding a temporal gear in either hand** also the echo: a rippling silhouette that bends the world behind it, with the ghost's name (silhouette within 48 blocks, name within 24). |

The wisp, seen by another player:

![The wisp seen by another player](images/W4.gif)

Take a gear in hand and the wisp becomes an echo, so you know whom you can bring back:

![From the wisp to the echo](images/W5.gif)

The look is drawn on each player's own computer. If the echo's shader does not work on a graphics card, only the wisp is shown. Spectators are never drawn.

<!-- settings: OutOfLives, Ghost.Visible -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Ghost.Visible` | `Nobody`, `Wisp`, `WispAndEcho` | `WispAndEcho` | — |
<!-- /settings -->

Other settings that matter to a ghost: `Place.At`, `Place.Radius`, `Time.Duration`, `Time.ShowTimer` ([Place and Exile](Place-and-Exile), [Time and Return](Time-and-Return)).

## Edge cases

- A ghost **cannot perform a ritual** and a gear in its hand does nothing: it would be a way out.
- Old 0.6.x configs migrate to `Ghost.Visible = Nobody` so an update does not change what players see.
- A ghost that dies (for example from a command) costs nothing and is a ghost again.
- A relog keeps the ghost where it was, as long as it is inside its limit.

## See also

[Spectator](Spectator) | [Rituals](Rituals) | [Place and Exile](Place-and-Exile) | [Afterlife Forms](Afterlife-Forms)
