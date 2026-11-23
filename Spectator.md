# Spectator

Like a ghost, but it passes through walls (the game's own spectator mode with pass-through on). `OutOfLives = Spectator`.

![The spectator flying through walls](images/W7.gif)

## How it works

The player can only watch. Unlike a ghost, a spectator is never drawn for other players (`Ghost.Visible` does not apply), so no wisp and no echo. The server turns pass-through back on every second in case the client toggles it. The same place and time rules as for a ghost apply, including the leash and the timer.

Notes:

- A spectator is invisible, so players cannot know who is waiting. `/rebirth ghosts` still lists them ([Commands and Permissions](Commands-and-Permissions)).
- Rituals work as for any other form, see [Rituals](Rituals).
- 0.6.x configs with `GhostNoClip: true` migrate to `Spectator`.

<!-- settings: OutOfLives -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
<!-- /settings -->

## See also

[Ghost](Ghost) | [Place and Exile](Place-and-Exile) | [Afterlife Forms](Afterlife-Forms)
