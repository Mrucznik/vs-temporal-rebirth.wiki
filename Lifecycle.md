# Lifecycle

After a player loses the last life, the penalty has three phases: **Dying**, **Serving** and **Returning**. The server saves the phase with the world. A logout, a crash or a restart does not lose it. The phase names are internal. Players do not see them.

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

## Phases

| Phase | What happens |
|---|---|
| **Dying** | The mod counts the death that used the last life. About 1.5 seconds later the mod revives the player and gives the player the form that the settings define. The game's death screen would open at 2.5 seconds, so the mod acts first. The announcement `Messages.AnnounceOut` goes to everyone. |
| **Serving** | The player is a ghost, a spectator, a zombie or a normal player held in a place, or is banned. The clock runs in **real time**, also while the player is offline. A ritual or an admin can end the phase early. |
| **Returning** | The mod moves the player to the return point. The mod waits until the land there is loaded. Then the player is mortal again, with `Return.Lives` lives and the set health and satiety. The mod removes the player from the list of players out of lives. |

The mod **freezes** these settings at the moment of death: `OutOfLives`, `Ghost.*`, `Zombie.*`, `Place.*`, `Time.*` and `Return.*`. A change of preset does not affect players who are already out of lives. The mod reads the settings for lives, ritual, administration and messages at the time of use.

## Logout and login in each phase

| Phase | Logout | Login |
|---|---|---|
| **Dying** | The mod gives the player the form at the next login. A banned player is refused at login. The ban counts from the moment of death. | The player gets the form that the settings define. |
| **Serving** | The time keeps running. | The mod restores the state of the player. If the player was traveling to the place, died, or is outside the barrier, the mod moves the player to the start place again. If the time ended while the player was offline, the return starts at once. |
| **Serving, banned** | The player is already disconnected. | The server refuses the player and shows `Messages.Ban` until the time ends. A ritual or an admin can lift the ban. The player then returns at the next login. |
| **Returning** | The mod saves the return. | The mod continues the return. The player arrives at the return point. |

If a ritual or an admin revives a player **while the player is offline**, the mod moves the player to the return point at the next login.

## Edge cases

- **A death while out of lives** (zombie, normal player) costs nothing and does not free the player. The mod gives the player the same form again. If the death occurs within 60 seconds after the player was put at the place and `Place.At` is `Body`, the mod moves the player to the spawn point. The place of death is dangerous. See [Place and Exile](Place-and-Exile).
- **Sea or lava at the place of death:** the mod moves the player to the spawn point instead.
- **Unlimited `playerlives`:** if an admin sets `playerlives` back to unlimited, the mod releases all waiting players. The mod does the same when it disables itself after a game update. See [Compatibility](Compatibility#game-updates).
- **Entries from 0.6.x** in a savegame are treated as ghosts in the Serving phase. They use the settings that were active at the first start of the new version.
- **Being downed** while out of lives costs nothing and does not free the player. See [Compatibility](Compatibility#downed).

## See also

[Afterlife Forms](Afterlife-Forms) | [Time and Return](Time-and-Return) | [Rituals](Rituals) | [Lives](Lives)
