# Place and Exile

Where a player out of lives stays, and how far they may go. `Place.*` applies to the forms Ghost, Spectator, Zombie and Player; a Ban has no place.

![The exile: the edge, the leash, the timer](images/M4.gif)

## How it works

`Place.At` chooses the **start place**, where the player is put when they lose the last life:

| Value | Start place |
|---|---|
| `Body` | where they died. Ghosts are lifted out of blocks; walking forms are put on safe ground nearby. If there is none (sea, a lake of lava) they go to their spawn point instead. |
| `Spawn` | their usual spawn point |
| `Fixed` | the place marked with `/rebirth point set start`, one for everyone. Without a marked place the log says so and the player stays where they died. |
| `Zone` | an area made of land claims, see below |

`Place.Radius` limits how far from the start place a player may go (blocks, sphere around it). `0` means no limit. It does not apply to `Zone`.

### The leash

![The leash](images/T3.gif)

The player's own client stops them at the edge: the wall is almost invisible from afar, shows only up close, and glows where it is hit. The server only checks every second and pulls back someone who is more than 8 blocks outside (for example after an admin teleport or lag). In a sphere, a walker returns to the last position inside, and a ghost lands on the edge where it was heading (from very far away, in the middle). In a zone, a player with no known position inside, for example after a restart, travels back to the zone. `Messages.TooFar` tells the player why, at most every 15 seconds.

<!-- settings: Place.At, Place.Radius -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Place.At` | `Body`, `Spawn`, `Fixed`, `Zone` | `Body` | Exile: `Fixed` |
| `Place.Radius` | whole number 0…10000; `0` = no limit | `24` | Undead: `0`; Exile: `128` |
<!-- /settings -->

![Setting the start place](images/W12.gif)

## Marked places

`/rebirth point set <start|return|ritual>` marks where you stand (a player must run it); `/rebirth point clear <name>` removes it; `/rebirth point show` lists all three.

| Point | Used by |
|---|---|
| `start` | `Place.At = Fixed`, and as the preferred start inside a `Zone` |
| `return` | `Return.At = Fixed` |
| `ritual` | `Ritual.Where = FixedPlace` |

Setting and clearing need the `Admin.AllowPoints` switch and the `temporalrebirth.points` privilege ([Commands and Permissions](Commands-and-Permissions)). The coordinates are shown as players see them in game. After a setting that needs a point that is not marked, the answer to `/rebirth preset`, `config` or `import` reminds you.

## Zones from land claims

![A zone made of claims](images/W13.gif)

With `Place.At = Zone` the area is every land claim shared with the player group `Place.Group` (default `afterlife`). Claims only give the shape. Others may enter and keep their normal claim rights; players out of lives stay inside and get the rights of `Place.Access`.

| `Place.Access` | Player in the zone may |
|---|---|
| `Traverse` | only be there |
| `Use` | use doors, chests and other blocks, but not build |
| `All` (default) | build and break |

Zombie limits still apply on top ([Zombie](Zombie)). Ghosts and spectators touch nothing anyway. `Place.Access` is for Zombie and Player.

![A zone of claims, the player held inside](images/T4.gif)

Creating a zone (the configurator writes these commands for your group name; stand in opposite corners for `start` and `end`):

```
/group create afterlife
/land claim new
/land claim start
/land claim end
/land claim fullheight
/land claim add
/land claim grantgroup afterlife traverse
/land claim save afterlife
```

Notes:

- The player starts at the marked `start` place if it lies inside the zone, else where they died if that is inside, else at the nearest spot of the zone. Mark a `start` inside the zone.
- **No claims shared with the group means nobody is held**, and the server log says so. The configurator and the command answers warn about it.
- Zones are boxes. The client stops players smoothly at the edge, but no walls are drawn for zones yet.
- The server role limits the size of a claim.

<!-- settings: Place.Group, Place.Access -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Place.Group` | one word, up to 40 characters | `afterlife` | — |
| `Place.Access` | `Traverse`, `Use`, `All` | `All` | — |
<!-- /settings -->

## Exile

"Exile" is a way of using these settings: the player lives on in a distant place for a while. The `Exile` preset is `OutOfLives = Player`, `Place.At = Fixed`, `Place.Radius = 128`, 24 hours, `Return.DieAtEnd`. Its radius of 128 blocks is a loose fence around the marked place: the exile cannot simply walk away. Change the radius, or use a zone, for a different fence. See [Player](Player) and [Time and Return](Time-and-Return).

Dying in exile does not free the player:

![Dying in exile](images/W9.gif)

## Edge cases

- Within 60 seconds after rising, a second death with `Place.At = Body` moves a walking player to their spawn point, because their place is deadly.
- A change of settings does not move players already out of lives: their place and radius were frozen at their death.
- Land claims changed while someone is in the zone and they end up outside it: they are brought to the nearest spot of the zone. If no claim is left, nobody is held.

## See also

[Afterlife Forms](Afterlife-Forms) | [Time and Return](Time-and-Return) | [Configuration](Configuration)
