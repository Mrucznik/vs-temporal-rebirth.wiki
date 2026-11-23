# Temporal Rebirth

Temporal Rebirth is a mod for Vintage Story servers and single-player worlds. Players earn extra lives. A player who loses the last life is not removed for good. The player is under a penalty for a set time, then returns.

![The last death: a wisp, a gear, an echo, a ritual, and the return](images/M1.gif)

In the base game, limited lives (`playerlives`) end a character permanently. Temporal Rebirth changes two things:

- **Players can earn lives.** Using a temporal gear (the vanilla "set respawn point" action) gives extra lives.
- **Losing the last life starts a penalty.** The player becomes a ghost, a spectator, a zombie, a normal player held in a place, or a banned player. The player returns when the time ends. A ritual or an admin can end the penalty earlier.

You can configure the form, the place, the time, the return and the ritual. Six presets set all of them at once.

## Quick start

1. Install the mod on the server and on every client. Turn on limited lives: `/worldconfig playerlives 3`. Restart the server. Without a limit the mod does nothing. See [Installation](Installation).
2. Pick a preset. `/rebirth preset` lists the presets. `/rebirth preset Rescue` applies one. See [Presets](Presets).
3. Change single settings in the [web configurator](Configuration#the-web-configurator) or with `/rebirth config <setting> <value>`. A new setting applies to deaths from then on.

## Terms

The wiki uses these terms in the same meaning on every page.

| Term | Meaning |
|---|---|
| **Out of lives** | The player lost the last life. The player is under a penalty until the return. |
| **Penalty** | The period from the loss of the last life until the return. The settings `OutOfLives`, `Place.*`, `Time.*` and `Return.*` define it. See [Lifecycle](Lifecycle). |
| **Form** | What the player is during the penalty: [Ghost](Ghost), [Spectator](Spectator), [Zombie](Zombie), [Player](Player) or [Ban](Ban). Set by `OutOfLives`. See [Afterlife Forms](Afterlife-Forms). |
| **Place** | The area where the player must stay during the penalty. See [Place and Exile](Place-and-Exile). |
| **Start place** | The point where the player is put when the penalty starts. `Place.At` selects it. |
| **Barrier** | The boundary of the place. The client stops the player at the barrier. The client draws it as a thin wall. |
| **Marked place** | A point that an admin sets with `/rebirth point set`: `start`, `return` or `ritual`. |
| **Zone** | A place made of land claims. `Place.At = Zone` selects it. |
| **Exile** | The `Exile` preset: a normal player at a marked place for 24 hours. See [Place and Exile](Place-and-Exile#exile). |
| **Return** | The end of the penalty. The player is moved to the return point and has lives again. See [Time and Return](Time-and-Return). |
| **Ritual** | An action of a living player with a temporal gear. It ends the penalty of another player early. See [Rituals](Rituals). |
| **Caster** | The player who performs a ritual. |
| **Revive** | To end the penalty early, by a ritual or by `/rebirth revive`. |
| **Temporal gear** | The vanilla item. It sets the respawn point, gives lives, and is the item of a ritual. |
| **Wisp** | The light ball that other players see in place of a ghost. See [Ghost](Ghost#who-sees-it-ghostvisible). |
| **Echo** | The silhouette with a name that a player holding a temporal gear sees in place of a ghost's wisp. |
| **Timer** | The countdown at the top of the screen. `Time.ShowTimer` turns it on. |

## Map of the wiki

| Start | Systems | Administration | Other |
|---|---|---|---|
| [Installation](Installation) | [Lifecycle](Lifecycle) | [Configuration](Configuration) | [Compatibility](Compatibility) |
| [Presets](Presets) | [Lives](Lives) | [Commands and Permissions](Commands-and-Permissions) | [FAQ](FAQ) |
| | [Afterlife Forms](Afterlife-Forms) | [Messages and Translations](Messages-and-Translations) | |
| | [Place and Exile](Place-and-Exile) | | |
| | [Time and Return](Time-and-Return) | | |
| | [Rituals](Rituals) | | |

## Version

This wiki describes version **0.9** (the 0.9.0-dev builds). The mod converts a 0.6.x config automatically. See [Configuration](Configuration#migration-from-06x).
