# Place and Exile

The place is the area where a player out of lives must stay. `Place.*` applies to the forms Ghost, Spectator, Zombie and Player. A banned player has no place.

![The exile: the edge, the barrier, the timer](images/M4.gif)

## Behavior

`Place.At` selects the **start place**. The mod puts the player there when the player loses the last life:

| Value | Start place |
|---|---|
| `Body` | The place of death. The mod lifts a ghost out of blocks. The mod puts a walking player on safe ground nearby. If there is none (sea, lava), the player goes to the spawn point. |
| `Spawn` | The spawn point of the player. |
| `Fixed` | The place that an admin marks with `/rebirth point set start`. It is the same for all players. If no place is marked, the server log shows a message and the player stays where the player died. |
| `Zone` | An area made of land claims. See below. |

`Place.Radius` sets how far from the start place the player can go. The area is a sphere around the start place. The unit is blocks. `0` means no limit. `Place.Radius` does not apply to `Zone`.

### The barrier

![The barrier](images/T3.gif)

The barrier is the boundary of the place. The player's own client stops the player at the barrier. From far away the barrier is almost invisible. It becomes visible when the player is close, and it glows where the player touches it. The server checks every second. It moves back a player who is more than 8 blocks outside the barrier (for example after an admin teleport or lag).

- In a sphere, a walking player returns to the last position inside. A ghost lands on the barrier at the point where it was heading. From a very large distance, it lands at the center.
- In a zone, a player with no known position inside (for example after a restart) is moved back to the zone.
- `Messages.TooFar` tells the player the reason. The message appears at most every 15 seconds.

<!-- settings: Place.At, Place.Radius -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Place.At` | `Body`, `Spawn`, `Fixed`, `Zone` | `Body` | Exile: `Fixed` |
| `Place.Radius` | whole number 0…10000; `0` = no limit | `24` | Undead: `0`; Exile: `128` |
<!-- /settings -->

![Setting the start place](images/W12.gif)

## Marked places

An admin marks places with these commands:

- `/rebirth point set <start|return|ritual>` marks the place where you stand. A player must run it. The console cannot.
- `/rebirth point clear <name>` removes a marked place.
- `/rebirth point show` lists all three marked places.

| Marked place | Used by |
|---|---|
| `start` | `Place.At = Fixed`. In a `Zone`, it is the preferred start place. |
| `return` | `Return.At = Fixed` |
| `ritual` | `Ritual.Where = FixedPlace` |

Setting and clearing need the `Admin.AllowPoints` switch and the `temporalrebirth.points` privilege. See [Commands and Permissions](Commands-and-Permissions). The commands show coordinates as players see them in game. If a setting needs a marked place that does not exist, the answer to `/rebirth preset`, `config` or `import` says so.

## Zones from land claims

![A zone made of claims](images/W13.gif)

With `Place.At = Zone`, the zone is the sum of all land claims that are shared with the player group `Place.Group` (default `afterlife`). The claims define only the shape. Other players can enter the zone and keep their normal claim rights. Players who are out of lives must stay in the zone. They get the rights that `Place.Access` sets:

| `Place.Access` | The player in the zone can |
|---|---|
| `Traverse` | stay in the zone only |
| `Use` | use doors, chests and other blocks, but not build |
| `All` (default) | build and break |

The [zombie](Zombie) limits also apply. Ghosts and spectators cannot touch anything. `Place.Access` applies to Zombie and Player.

![A zone of claims, the player held inside](images/T4.gif)

To create a zone, run these commands. The configurator writes them for your group name. Stand in opposite corners for `start` and `end`:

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

- The player starts at the marked `start` place if it is inside the zone. If it is not, the player starts at the place of death if that is inside the zone. Otherwise the player starts at the nearest point of the zone. Mark a `start` place inside the zone.
- **If no claim is shared with the group, the mod holds nobody.** The server log shows a message. The configurator and the command answers show a warning.
- A zone is a box. The client stops players smoothly at its edge. The client does not draw a barrier for zones yet.
- The server role limits the size of a claim.

<!-- settings: Place.Group, Place.Access -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Place.Group` | one word, up to 40 characters | `afterlife` | — |
| `Place.Access` | `Traverse`, `Use`, `All` | `All` | — |
<!-- /settings -->

## Exile

"Exile" is a use of these settings. The player stays at a distant place for a time. The `Exile` preset sets `OutOfLives = Player`, `Place.At = Fixed`, `Place.Radius = 128`, `Time.Duration = 24h` and `Return.DieAtEnd = true`. The player must stay within 128 blocks of the marked place. To change the fence, change `Place.Radius` or use a zone. See [Player](Player) and [Time and Return](Time-and-Return).

A death in exile does not free the player:

![A death in exile](images/W9.gif)

## Edge cases

- If a walking player dies a second time within 60 seconds after rising and `Place.At = Body`, the mod moves the player to the spawn point. The place is dangerous.
- A change of settings does not move players who are already out of lives. The mod froze their place and radius at their death.
- An admin can change the land claims so that a player is outside the zone. The mod then moves the player to the nearest point of the zone. If no claim is left, the mod holds nobody.

## See also

[Afterlife Forms](Afterlife-Forms) | [Time and Return](Time-and-Return) | [Configuration](Configuration)
