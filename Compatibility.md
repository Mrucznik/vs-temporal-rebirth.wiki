
This page is for server admins. Players: see [What happens when you die](What-Happens-When-You-Die).

## Downed

The mod supports [Downed](https://mods.vintagestory.at/downed) but does not need it. The mod reads the state of Downed from the attributes of the player and runs `/downed revive`. It does not reference the code of Downed.

With Downed installed:

- `Lives.Count` can be `Downs` or `DownsFinalDeath`. Being downed then takes a life. See [Lives](Settings-Guide#lives). Without Downed these values work as `Deaths`. The server log shows a warning. The answers to `/rebirth preset`, `config` and `import` show a reminder.
- With `Deaths`, being downed costs nothing. Only the death that follows (bleeding out, giving up, execution) counts.
- A downed player cannot perform a [ritual](Rituals).
- Being downed while out of lives costs nothing and does not end the penalty. When the player returns, the mod stands the player up (`/downed revive`). The player then does not lose the life that the player gets at the return.
- When the mod revives a player itself, it clears the Downed flags "died while downed". This happens when the mod makes a ghost or a drifter, at a ritual and at the return. Downed does the same at a vanilla respawn.
- The attribute names of Downed are internal. The mod was tested with Downed **2.7.6** and **2.9.4**. With another version the mod logs a warning. If downed players can perform rituals, report it.

## Temporal Lives

Do **not** use Temporal Lives together with Temporal Rebirth. Both mods patch the same vanilla code (the respawn check and the use of a temporal gear). Only one of them can control it. Temporal Rebirth already includes lives from gears (`Lives.PerGear`, `Lives.Max`). The code of Temporal Rebirth is its own. It does not derive from Temporal Lives.

## Other mods

The mod changes these game methods with Harmony patches: the use of a temporal gear (start, step, stop, cancel and its hint), the respawn check, the join check, damage to players, item pickup, player physics (for the barrier) and the death screen. Another mod that changes the same method can get in the way, for example mods for graves or corpses, other life systems, revival mods, teleport commands or combat mods.

When every mod has started, Temporal Rebirth checks this for you. For each method that another mod changes too, the server log (and the client log) shows a warning:

```
[temporalrebirth] EntityPlayer.ShouldReceiveDamage is also changed by: some.mod.id. If it misbehaves, try without that mod and report it.
```

The warning does not mean that something is broken. It tells you where to look if a gear, a death or the barrier acts oddly. Downed is not listed, because it was tested together with this mod.

## Game updates

The mod works on Vintage Story **1.22.0 to 1.22.7**: it is built on 1.22.7, and every game method it patches is the same in 1.22.0. It changes some places in the game with Harmony patches. The mod applies each patch separately and logs a failure:

| Patch | Effect of a failure after a game update |
|---|---|
| respawn check | The mod switches the whole mechanic **off**. Lives work as unlimited. This prevents a half-working state. |
| join check | Bans do not work. The server disconnects banned players, but they can join again. |
| temporal gear | Gears give no lives. Rituals do not work. |
| pickup limit of drifters and exiles, protection after rising | These two functions stop working. |

If the log shows "Lives, ghosts and rituals are DISABLED", the mod needs an update for that game version.

## Other notes

- **Game mode changes:** the mod switches players between spectator and survival with the game's command `/player <name> gamemode ...`. The mod runs it as the server console. Other systems see a normal game mode change.
- **Rifts:** `Ritual.Where = Rift` needs rifts to be on in the world. They are on by default.
- **Land claims:** zones use the game's claims and groups ([Place and Exile](Settings-Guide#zones-from-land-claims)). Other claims inside a zone keep their own rules.
- **`temporalGearRespawnUses`:** with `Lives.PerGear = -1`, the number of lives per gear is the value of this world setting. If it is 0, the game does not let gears set the spawn point and the mod gives no lives.
- **Clients:** the mod runs on both sides. Players get it from the Mod DB automatically when they join the server.
- **The death screen:** the mod changes it on the client to show the lives that the server sends.

## See also

[Installation](Installation) | [Lives](Lives) | [FAQ](FAQ)
