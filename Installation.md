
This page is for server admins. Players: see [What happens when you die](What-Happens-When-You-Die).

## Requirements

- Vintage Story **1.22** (1.22.0 to 1.22.7). The mod declares 1.22.0 as its least game version.
- The mod must run on the **server and on every client** (`requiredOnClient` and `requiredOnServer` are both true). The client draws the timer, the wisp, the echo and the barrier. Players do not need to install it by hand. When they join, the game offers to download the server's mods from the Mod DB.
- Optional: the [Downed](Compatibility#downed) mod. Only the `Downs` and `DownsFinalDeath` values of `Lives.Count` need it.
- Do **not** install Temporal Lives together with this mod. See [Compatibility](Compatibility#temporal-lives).

## Install

1. Download `temporalrebirth_<version>.zip` from the [Mod DB page](https://mods.vintagestory.at/show/mod/73648) or from the [GitHub releases](https://github.com/Mrucznik/vs-temporal-rebirth/releases).
2. Put the zip, unpacked or not, in the server's `Mods` folder. In single player, use your own `Mods` folder. Clients download the mod from the Mod DB when they join. Copy a build that is not on the Mod DB (for example a test version) to each client by hand.
3. Turn on limited lives in the world and restart the server:

   ```
   /worldconfig playerlives 3
   ```

   `playerlives` is the number of lives that everyone has at the start. A negative value means unlimited lives. With unlimited lives the mod does nothing.

## Config file

At the first start the server writes `ModConfig/temporalrebirth.json` in its data folder. The file has a comment on every setting, in the server's language. See [Configuration](Configuration) for the format. You can also change settings in game. See [Commands and Permissions](Commands-and-Permissions).

## First-time setup

1. **Choose a preset.** The default is `Ghost` on a dedicated server and `DontStarve` in single player. See the table below.
2. **Mark the places that the preset needs.** Stand on the point and run `/rebirth point set start`. Use `return`, `ritual`, `self` or `offer` instead of `start` if your settings need them. When a needed place is missing, the answer to the command says so. See [Place and Exile](Settings-Guide#marked-places).
3. **Check the result.** Run `/rebirth config show`. Then test a death with a spare character: run `/rebirth setlives <player> 0` and kill the player. See the [FAQ](FAQ).
4. **Decide who can use admin commands.** See [Commands and Permissions](Commands-and-Permissions#privileges).

## Choosing a preset

| You want | Preset |
|---|---|
| The player waits as a ghost. Friends can shorten the wait. | `Ghost` (default on a server) or `Rift` |
| The player keeps playing, with limits. | `Drifter` |
| The player waits for a time in a place built for the dead. | `Afterlife` |
| The player cannot join the server for a time. | `Timeout` or `Hardcore` |

Details and a comparison table: [Presets](Presets).
