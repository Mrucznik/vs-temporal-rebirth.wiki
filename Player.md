# Player

The player plays normally. Only the place and the time limit the player. Set `OutOfLives = Player` (preset `Exile`).

![Dying in exile does not free the player](images/W9.gif)

## Behavior

The mod makes the player a survival player and moves the player to the [place](Place-and-Exile). A zombie has item limits. A player in this form has none. The player can use items, open chests and build. Only a zone can limit this. In a zone, `Place.Access` sets what the player can do: `Traverse` (stay only), `Use` (use blocks) or `All` (build and break).

Use this form for a penalty that depends on the situation, not on rules. For example: a long way from the base, or a place without a base. The `Exile` preset moves the player to a marked place for 24 hours. When the time ends, `Return.DieAtEnd` kills the player. The belongings drop by the world's rules. The death costs no life. The player returns at the spawn point with all starting lives.

<!-- settings: OutOfLives, Place.Access, Return.DieAtEnd -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Place.Access` | `Traverse`, `Use`, `All` | `All` | — |
| `Return.DieAtEnd` | `true`, `false` | `false` | Exile: `true` |
<!-- /settings -->

## Edge cases

- **A death in exile does not free the player.** The player rises again at the place. The clock continues.
- For 5 seconds after the player rises, nothing can hurt the player. See [Time and Return](Time-and-Return#protection-after-rising).
- A player with no distance limit and no zone can leave the place without a penalty. The `Exile` preset sets `Place.Radius = 128`. The player must stay within 128 blocks of the marked place. With `Place.Radius = 0` the player can walk away. Set a radius or use a zone to prevent this.
- Players who are out of lives cannot perform rituals.

## See also

[Zombie](Zombie) | [Place and Exile](Place-and-Exile) | [Time and Return](Time-and-Return)
