# Ban

The player is kicked and cannot join until the time ends or someone lifts the ban. `OutOfLives = Ban` (presets `Timeout` and `Hardcore`).

![A ritual lifts a ban](images/W11.gif)

## How it works

1. The last life is lost. The player is disconnected a moment later with the text of `Messages.Ban`, which can contain `{time}` (when they can return) and `{player}`.
2. Trying to join before the time ends is refused with the same text. The ban counts from the moment of death, even for someone who left before it was applied.
3. When the time ends, the player may join and returns at their next login, with `Return.Lives` lives, at `Return.At`.
4. With `Time.Duration = forever` there is no time. The player sees "You are out of lives. Only a ritual or an admin can bring you back." (or your own `Messages.Ban`, where `{time}` is replaced with `-`).

### Lifting a ban

- **By a ritual**, if `Ritual.CanLiftBan` is on and `Ritual.Where` is `Rift`, `FixedPlace` or `Anywhere`. The banned player can be **offline**. With `NearPlayer` a ban cannot be lifted, because a banned player is never next to anyone. The player returns at their next login at the place `Ritual.ReviveAt` says. See [Rituals](Rituals).
- **By an admin** with `/rebirth revive <player>`; works for offline players too ([Commands and Permissions](Commands-and-Permissions)).

![The ban form](images/M2-ban.gif)

<!-- settings: OutOfLives, Ritual.CanLiftBan, Messages.Ban -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Ritual.CanLiftBan` | `true`, `false` | `true` | — |
| `Messages.Ban` | text, up to 300 characters | `""` (the mod's own text) | — |
<!-- /settings -->

Place and distance settings (`Place.*`), the timer, and `Return.DieAtEnd` do nothing for a ban.

## Edge cases

- A custom `Messages.Ban` without `{time}` hides when the player can return. The web configurator warns about it.
- `Hardcore` (7 days, no ritual) can be undone only by an admin or the server console.
- If the patch that turns players away on join fails after a game update, players are disconnected but can rejoin. The server log says so.

## See also

[Rituals](Rituals) | [Time and Return](Time-and-Return) | [Afterlife Forms](Afterlife-Forms)
