# Lifecycle

After a player loses their last life they go through three phases: **Dying**, **Serving** and **Returning**. The phase is saved with the world, so a logout, a crash or a server restart at any moment does not lose it. (The phase names are internal; players never see them.)

![Relogging during every transition](images/T9.gif)

```mermaid
stateDiagram-v2
    [*] --> Alive
    Alive --> Alive: death with lives left
    Alive --> Dying: last life lost
    Dying --> Serving: after about 1.5 s the player becomes ghost or zombie or other form
    Serving --> Serving: dies again, costs nothing, does not free
    Serving --> Returning: time is up
    Serving --> Returning: ritual
    Serving --> Returning: admin revive or setlives
    Returning --> Alive: arrives and is mortal again
```

## How it works

| Phase | What happens |
|---|---|
| **Dying** | The death that used the last life was counted. About 1.5 seconds later (before the game's death screen would open at 2.5 s) the player is revived and turned into what the settings say. The announcement `Messages.AnnounceOut` goes to everyone. |
| **Serving** | The player is a ghost, a spectator, a zombie or a normal player held in a place, or is banned. The clock runs in **real time**, also while the player is offline. A ritual or an admin can end it early. |
| **Returning** | The player is moved to the destination, the mod waits until the land there is loaded, and only then turns them mortal again, with `Return.Lives` lives and the configured health and satiety. The player is then removed from the list of players out of lives. |

The settings of the form, place, time and return are **frozen at the moment of death** (`OutOfLives`, `Ghost.*`, `Zombie.*`, `Place.*`, `Time.*`, `Return.*`). Changing a preset later does not move anyone already out of lives. Lives, ritual, administration and messages settings are read live.

## Logout and login in each phase

| Phase | Logging out | Logging in |
|---|---|---|
| **Dying** | The conversion happens at the next login. A banned player is turned away at the door (the ban counts from the moment of death). | The player becomes what the settings say. |
| **Serving** | The time keeps running. | The player is put back in the same state. If they were travelling to their place, died, or are outside their limit, they are sent to the start place again. If the time ended meanwhile, they start returning straight away. |
| **Serving, banned** | Already disconnected. | Refused with the text of `Messages.Ban` until the time ends. A ritual or an admin can lift it; the player then returns at their next login. |
| **Returning** | The journey is saved. | The journey starts again and the player arrives at the destination. |

A player brought back by a ritual or an admin **while offline** is moved to their destination at the next login.

## Edge cases

- **Dying while out of lives** (zombie, normal player) costs nothing and does not free the player. They are turned into the same thing again. If it happens within 60 seconds after they were let loose at their place, and `Place.At` is `Body`, they are moved to their spawn point, because where they died is a deadly place. See [Place and Exile](Place-and-Exile).
- **Falling into the sea or lava** at the place of death: the player is moved to their spawn point instead of the place of death.
- **If the world's `playerlives` is set back to unlimited** (or the mod disables itself after a game update, see [Compatibility](Compatibility#game-updates)), everyone waiting is released.
- **Entries from 0.6.x** found in a savegame are treated as ghosts already serving, bound to the settings in force at the first start of the new version.
- **Being downed** while out of lives costs nothing and does not set anyone free, see [Compatibility](Compatibility#downed).

## See also

[Afterlife Forms](Afterlife-Forms) | [Time and Return](Time-and-Return) | [Rituals](Rituals) | [Lives](Lives)
