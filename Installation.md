# Installation

## Requirements

- Vintage Story **1.22.7** (the version the mod declares as its dependency).
- The mod runs on the **server and on every client** (`requiredOnClient` and `requiredOnServer` are both true); the client draws the timer, the wisp, the echo and the barrier. Players don't have to install it by hand: when they join, the game offers to download the server's mods from the Mod DB.
- Optional: the [Downed](Compatibility#downed) mod, needed only for the `Downs` and `DownsFinalDeath` modes of `Lives.Count`.
- Do **not** install Temporal Lives together with this mod, see [Compatibility](Compatibility#temporal-lives).

## Install

1. Download `temporalrebirth_<version>.zip` from the [Mod DB page](https://mods.vintagestory.at/show/mod/73648) or from the [GitHub releases](https://github.com/Mrucznik/vs-temporal-rebirth/releases).
2. Put the zip, unpacked or not, in the server's `Mods` folder (single player: your own `Mods` folder). Clients get it from the Mod DB when they join; only a build that is not on the Mod DB (e.g. a test version) has to be copied to each client by hand.
3. Turn on limited lives in the world and restart the server:

   ```
   /worldconfig playerlives 3
   ```

   `playerlives` is the number of lives everyone starts with. A negative value means unlimited lives, and then the mod does nothing.

## Where the config lives

On the first start with the mod the server writes `ModConfig/temporalrebirth.json` inside its data folder, with a comment on every setting in the server's language. See [Configuration](Configuration) for the format. Settings can also be changed in game with commands, see [Commands and Permissions](Commands-and-Permissions).

## First-time setup

1. **Choose a preset** (next section). The default is `Classic`.
2. **Mark the places the preset needs.** Stand where you want the place and run `/rebirth point set start` (and `return` or `ritual` if your settings use them). After changing settings, the command answers with a reminder when a needed place is missing. See [Place and Exile](Place-and-Exile#marked-places).
3. **Check the result** with `/rebirth config show` and test a death on a throwaway character (`/rebirth setlives <player> 0` followed by a kill; see [FAQ](FAQ)).
4. Decide who may use admin commands, see [Commands and Permissions](Commands-and-Permissions#privileges).

## Choosing a preset

| You want | Preset |
|---|---|
| Death costs a day, but friends can shorten it | `Classic` (default) or `Rescue` |
| The player keeps playing, weakened | `Undead` |
| A penalty that is a journey | `Exile` |
| A clean break from the server | `Timeout` or `Hardcore` |

Details and a comparison table: [Presets](Presets).
