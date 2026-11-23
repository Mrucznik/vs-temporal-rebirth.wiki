# Temporal Rebirth

Hardcore lives you can earn, and a way back when they run out. A Vintage Story mod for servers and single-player worlds.

![The last death: a wisp, a gear, an echo, a ritual, and the way back](images/M1.gif)

In the base game, limited lives (`playerlives`) end a character for good. Temporal Rebirth changes two things:

- **Lives can be earned.** Using a temporal gear (the vanilla "set respawn point" action) gives extra lives.
- **Losing the last life is not the end.** The player becomes something else for a while (a ghost, a spectator, a zombie, a normal player held in a place, or a banned player) and comes back after a set time, or sooner if another player performs a ritual with a temporal gear.

Everything about that "something else" is configurable: what the player becomes, where they stay, for how long, how they return, and who may bring them back. Six presets cover the common styles.

## Quick start

1. **Install the mod** on the server and on every client, and turn on limited lives in the world: `/worldconfig playerlives 3`, then restart the server. Without a limit the mod does nothing. See [Installation](Installation).
2. **Pick a preset:** `/rebirth preset` lists them, `/rebirth preset Rescue` uses one. See [Presets](Presets).
3. **Fine-tune** in the [web configurator](Configuration#the-web-configurator) or with `/rebirth config <setting> <value>`. Settings apply to deaths from then on.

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

This wiki describes version **0.9** (the 0.9.0-dev builds). Older 0.6.x configs are converted automatically, see [Configuration](Configuration#migration-from-06x).
