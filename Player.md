# Player

The player plays on normally. Only the place and the time limit them. `OutOfLives = Player` (preset `Exile`).

![Dying in exile does not free you](images/W9.gif)

## How it works

The player is turned into an ordinary survival player and moved to their [place](Place-and-Exile). Unlike a zombie, they can use items, open chests and build, unless a zone limits it: inside a zone, `Place.Access` says whether they may only be there (`Traverse`), use blocks (`Use`) or build and break (`All`).

This form is for penalties that are about circumstances rather than rules: a long way from home, a hostile place, a day without a base. The `Exile` preset moves the player to a marked place for 24 hours. At the end `Return.DieAtEnd` kills them (belongings drop by the world's rules, and the death costs no life) and they come back at their spawn point with all starting lives.

<!-- settings: OutOfLives, Place.Access, Return.DieAtEnd -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Place.Access` | `Traverse`, `Use`, `All` | `All` | — |
| `Return.DieAtEnd` | `true`, `false` | `false` | Exile: `true` |
<!-- /settings -->

## Edge cases

- **Dying in exile does not free you.** The player rises again at their place, the clock keeps running.
- For 5 seconds after they rise nothing can hurt them, see [Time and Return](Time-and-Return#protection-after-rising).
- A normal player with no distance limit and no zone hardly notices the penalty. The `Exile` preset sets `Place.Radius = 128`, so they stay within 128 blocks of the marked place. With `Place.Radius = 0` they could walk away; set a radius or use a zone to hold them.
- Players out of lives cannot perform rituals.

## See also

[Zombie](Zombie) | [Place and Exile](Place-and-Exile) | [Time and Return](Time-and-Return)
