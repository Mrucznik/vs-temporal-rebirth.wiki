# Afterlife Forms

`OutOfLives` sets the form of a player who lost the last life. The form defines what the player can do. Two other settings define [where the player stays](Place-and-Exile) and [for how long](Time-and-Return).

![The four forms: ghost, zombie, exile, ban](images/M2-ghost.gif)

## Forms

| Form | Page | Game mode | Movement | Interaction with the world | Visible to others |
|---|---|---|---|---|---|
| `Ghost` | [Ghost](Ghost) | spectator, **no** pass-through | flies | none | a wisp. A player who holds a temporal gear also sees an echo (`Ghost.Visible`). |
| `Spectator` | [Spectator](Spectator) | spectator, pass-through blocks | flies through walls | none | no |
| `Zombie` | [Zombie](Zombie) | survival | walks | only with `Zombie.CanUseItems`; bare-handed attacks are always allowed | tinted body and glow (`Zombie.Glow`) |
| `Player` | [Player](Player) | survival | walks | full (in a zone: as `Place.Access` says) | as a normal player |
| `Ban` | [Ban](Ban) | none, the player is kicked | cannot join | none | no |

<!-- settings: OutOfLives -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
<!-- /settings -->

## Common rules

- The form applies when the player loses the last life. The mod uses the settings of that moment ([Lifecycle](Lifecycle)).
- Ghost, Spectator, Zombie and Player have a [place](Place-and-Exile) and a [time](Time-and-Return). Ban has only a time.
- A [ritual](Rituals) or an admin can end the penalty early. A ritual works only if `Ritual.Where` allows it. A ritual reaches only online players. The exception is a banned player: a ritual can revive a banned player who is offline if `Ritual.CanLiftBan` is on.
- Each form has a message for the player: `Messages.Ghost`, `Messages.Spectator`, `Messages.Zombie`, `Messages.Player`, `Messages.Ban`. See [Messages and Translations](Messages-and-Translations).

## See also

[Presets](Presets) | [Lifecycle](Lifecycle) | [Rituals](Rituals)
