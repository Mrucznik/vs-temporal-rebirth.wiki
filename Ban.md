# Ban

The server kicks the player. The player cannot join until the time ends or someone lifts the ban. Set `OutOfLives = Ban` (presets `Timeout` and `Hardcore`).

![A ritual lifts a ban](images/W11.gif)

## Behavior

1. The player loses the last life. A moment later the server disconnects the player and shows the text of `Messages.Ban`. The text can contain `{time}` (when the player can return) and `{player}`.
2. If the player tries to join before the time ends, the server refuses with the same text. The ban counts from the moment of death. This is also true if the player left before the server applied the ban.
3. When the time ends, the player can join. The player returns at the next login, with `Return.Lives` lives, at `Return.At`.
4. With `Time.Duration = forever` there is no end time. The player sees "You are out of lives. Only a ritual or an admin can bring you back." If you set your own `Messages.Ban`, the server replaces `{time}` with `-`.

### Lifting a ban

- **By a ritual.** This works if `Ritual.CanLiftBan` is on and `Ritual.Where` is `Rift`, `FixedPlace` or `Anywhere`. The banned player can be **offline**. With `NearPlayer` a ritual cannot lift a ban, because a banned player is never near another player. The player returns at the next login, at the place that `Ritual.ReviveAt` selects. See [Rituals](Rituals).
- **By an admin.** Use `/rebirth revive <player>`. It also works for offline players. See [Commands and Permissions](Commands-and-Permissions).

![The ban form](images/M2-ban.gif)

<!-- settings: OutOfLives, Ritual.CanLiftBan, Messages.Ban -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Ritual.CanLiftBan` | `true`, `false` | `true` | — |
| `Messages.Ban` | text, up to 300 characters | `""` (the mod's own text) | — |
<!-- /settings -->

The `Place.*` settings, the timer and `Return.DieAtEnd` have no effect on a ban.

## Edge cases

- If your own `Messages.Ban` has no `{time}`, the player does not see when the ban ends. The web configurator shows a warning.
- Only an admin or the server console can end a `Hardcore` ban early (7 days, no ritual).
- If the join patch fails after a game update, the server disconnects banned players, but they can join again. The server log reports the failure.

## See also

[Rituals](Rituals) | [Time and Return](Time-and-Return) | [Afterlife Forms](Afterlife-Forms)
