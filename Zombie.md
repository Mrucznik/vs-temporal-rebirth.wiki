# Zombie

A zombie walks, with limits. Set `OutOfLives = Zombie` (preset `Undead`).

![A zombie: glow, failing to open a chest](images/W8.gif)

## Behavior

A zombie is a survival player who is out of lives. It can walk, fight and take damage. Without `Zombie.CanUseItems` the zombie:

- cannot use an item in the hand,
- cannot pick up items from the ground,
- cannot use blocks (chests, doors and similar),
- cannot place or break blocks,
- cannot interact with creatures (no mounting, feeding or trading).

A zombie **can attack with bare hands**. An attack with an item in the hand is refused.

With `Zombie.CanUseItems = true` these limits do not apply. Only the place and the time limit the zombie.

`Zombie.Glow` tints the body and adds a glow. All players see it. With `Zombie.Glow` off, other players see a normal player.

The limits also apply in a [zone](Place-and-Exile#zones-from-land-claims). `Place.Access` can allow use or building in the zone, but the zombie rules still stop the zombie.

<!-- settings: OutOfLives, Zombie.CanUseItems, Zombie.Glow -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
| `Zombie.CanUseItems` | `true`, `false` | `false` | — |
| `Zombie.Glow` | `true`, `false` | `true` | — |
<!-- /settings -->

## Day, night, lava and water

![A zombie by day and by night](images/T6.gif)

![A zombie in lava and in water](images/T8.gif)

## Edge cases

- A zombie that dies loses no life and is not freed. It rises again as a zombie, and the timer continues. If it dies within 60 seconds after it rises and `Place.At` is `Body`, the mod moves it to its spawn point.
- For 5 seconds after it rises, nothing can hurt the zombie. See [Time and Return](Time-and-Return#protection-after-rising).
- `Return.DieAtEnd` makes the zombie die just before the time ends. See [Time and Return](Time-and-Return).
- The `Undead` preset sets `Place.Radius = 0`. The zombie then has no distance limit.

## See also

[Player](Player) | [Place and Exile](Place-and-Exile) | [Afterlife Forms](Afterlife-Forms)
