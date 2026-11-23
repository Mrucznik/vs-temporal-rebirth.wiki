# Compatibility

## Downed

The [Downed](https://mods.vintagestory.at/downed) mod is supported without being required. The mod reads Downed's state through the player's attributes and runs `/downed revive`; it does not reference Downed's code.

What changes when Downed is installed:

- `Lives.Count` can be `Downs` or `DownsFinalDeath`: being downed takes a life ([Lives](Lives#what-costs-a-life-livescount)). Without Downed these modes fall back to `Deaths`, with a warning in the log and a reminder after `/rebirth preset`, `config` and `import`.
- With `Deaths` the downed state itself costs nothing: only the death that follows (bleeding out, giving up, execution) counts.
- A downed player cannot perform a [ritual](Rituals).
- Being downed while out of lives costs nothing and does not free the player. When such a player returns, the mod stands them up (`/downed revive`) so that this does not cost the life they come back with.
- When the mod revives a player itself (turning them into a ghost or zombie, a ritual, the return) it clears Downed's "died while downed" flags, as Downed does at a vanilla respawn.
- Downed's attribute names are internals. The mod was checked against Downed **2.7.6** and **2.9.4**; with another version it logs a warning, and if downed players can perform rituals, report it.

## Temporal Lives

Do **not** use Temporal Lives together with Temporal Rebirth. Both patch the same vanilla code (the respawn check and the use of a temporal gear), so they cannot both be in charge. Temporal Rebirth already includes earning lives from gears (`Lives.PerGear`, `Lives.Max`). Temporal Rebirth's code is its own and does not derive from Temporal Lives.

## Game updates

The mod is built for Vintage Story **1.22.7** and changes a few places in the game with Harmony patches. Each patch is applied on its own, and a failure is logged:

| Patch | If it fails after a game update |
|---|---|
| respawn check | the whole mechanic switches itself **off** (lives behave as unlimited), instead of working half-way |
| join check | bans do not hold: banned players are disconnected but can rejoin |
| temporal gear | gears give no lives and rituals do not work |
| zombie pickup, protection after rising | those two details stop working |

If the log shows "Lives, ghosts and rituals are DISABLED", the mod needs an update for that game version.

## Other notes

- **Game mode changes:** the mod switches players between spectator and survival with the game's own `/player <name> gamemode ...` command, run as the server console on the player's behalf, so other systems see an ordinary game-mode change.
- **Rifts:** `Ritual.Where = Rift` needs rifts to be enabled in the world (they are by default).
- **Land claims:** zones use the game's claims and the group system ([Place and Exile](Place-and-Exile#zones-from-land-claims)). Other claims inside a zone keep their own rules.
- **`temporalGearRespawnUses`:** with `Lives.PerGear = -1` the number of lives per gear follows this world setting; if it is 0 the game does not let gears set the spawn point and the mod gives no lives.
- **Single player and servers:** the mod runs on both sides and must be installed on clients and on the server.
- **The death screen** is changed on the client to show the server's count of lives.

## See also

[Installation](Installation) | [Lives](Lives) | [FAQ](FAQ)
