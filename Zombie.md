# Zombie

The body keeps walking, with restrictions. `OutOfLives = Zombie` (preset `Undead`).

![A zombie: glow, failing to open a chest](images/W8.gif)

## How it works

A zombie is a normal survival player who is out of lives. It can walk, fight and be hurt, but without `Zombie.CanUseItems` it:

- cannot use anything held in the hand,
- cannot pick items up from the ground,
- cannot use blocks (chests, doors and the like),
- cannot place or break blocks,
- cannot interact with creatures (no mounting, no feeding, no trading); **it can attack with bare hands**, and attacking with an item in hand is refused.

With `Zombie.CanUseItems = true` those limits are lifted and only the place and the time remain.

`Zombie.Glow` colours the body and adds a glow that everybody sees. With it off, other players see an ordinary player.

The limits stay in force in a [zone](Place-and-Exile#zones-from-land-claims): `Place.Access` can allow using or building there, but the zombie rules come on top and still stop it.

<!-- settings: OutOfLives, Zombie.CanUseItems, Zombie.Glow -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Zombie.CanUseItems` | `true`, `false` | `false` | — |
| `Zombie.Glow` | `true`, `false` | `true` | — |
<!-- /settings -->

## Day and night, lava and water

![A zombie in a day and a night](images/T6.gif)

![A zombie in lava and water](images/T8.gif)

## Edge cases

- Dying as a zombie costs nothing and does not free the player: they rise again as a zombie, and the timer keeps going. Dying within 60 seconds after rising, when `Place.At` is `Body`, moves them to their spawn point.
- For 5 seconds after rising nothing can hurt a zombie, see [Time and Return](Time-and-Return#protection-after-rising).
- `Return.DieAtEnd` makes a zombie die just before the time ends, see [Time and Return](Time-and-Return).
- The `Undead` preset also removes the distance limit, so the zombie walks the world.

## See also

[Player](Player) | [Place and Exile](Place-and-Exile) | [Afterlife Forms](Afterlife-Forms)
