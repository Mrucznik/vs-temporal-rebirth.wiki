# Spectator

A spectator is like a ghost, but it passes through walls. It uses the game's spectator mode with pass-through turned on. Set `OutOfLives = Spectator`.

![The spectator flying through walls](images/W7.gif)

## Behavior

The player can only watch. Other players never see a spectator, so `Ghost.Visible` does not apply: there is no wisp and no echo. Every second the server turns pass-through on again, in case the client turns it off. The rules for place and time are the same as for a ghost, including the barrier and the timer.

- Players cannot see who is waiting. `/rebirth ghosts` lists the waiting players. See [Commands and Permissions](Commands-and-Permissions).
- Rituals work as for any other form. See [Rituals](Rituals).
- The migration of a 0.6.x config with `GhostNoClip: true` sets `Spectator`.

<!-- settings: OutOfLives -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
<!-- /settings -->

## See also

[Ghost](Ghost) | [Place and Exile](Place-and-Exile) | [Afterlife Forms](Afterlife-Forms)
