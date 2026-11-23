# Afterlife Forms

What a player becomes after losing the last life is set by `OutOfLives`. The form decides what they can do; [where they stay](Place-and-Exile) and [for how long](Time-and-Return) are separate settings.

![The four forms: ghost, zombie, exile, ban](images/M2-ghost.gif)

## The forms

| Form | Page | In game mode terms | Moves | Touches the world | Seen by others |
|---|---|---|---|---|---|
| `Ghost` | [Ghost](Ghost) | spectator, **no** pass-through | flies | no | wisp, and an echo for players holding a temporal gear (`Ghost.Visible`) |
| `Spectator` | [Spectator](Spectator) | spectator, pass-through blocks | flies through walls | no | no |
| `Zombie` | [Zombie](Zombie) | survival | walks | only with `Zombie.CanUseItems`; bare-handed attacks always | tinted and glowing (`Zombie.Glow`) |
| `Player` | [Player](Player) | survival | walks | yes (in a zone: as `Place.Access` says) | normally |
| `Ban` | [Ban](Ban) | none, kicked | cannot join | no | no |

<!-- settings: OutOfLives -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `OutOfLives` | `Ghost`, `Spectator`, `Zombie`, `Player`, `Ban` | `Ghost` | Undead: `Zombie`; Exile: `Player`; Timeout: `Ban`; Hardcore: `Ban` |
<!-- /settings -->

## What is common

- The form applies to the player when the last life is lost, with the settings of that moment ([Lifecycle](Lifecycle)).
- Ghost, Spectator, Zombie and Player are tied to a [place](Place-and-Exile) and a [time](Time-and-Return); Ban is only a time.
- All of them can be brought back early by a [ritual](Rituals) (if `Ritual.Where` allows it) or by an admin. A ritual reaches online players only, except banned players, who can be revived offline if `Ritual.CanLiftBan` is on.
- Each form has a message the player sees: `Messages.Ghost`, `Messages.Spectator`, `Messages.Zombie`, `Messages.Player`, `Messages.Ban` ([Messages and Translations](Messages-and-Translations)).

## See also

[Presets](Presets) | [Lifecycle](Lifecycle) | [Rituals](Rituals)
