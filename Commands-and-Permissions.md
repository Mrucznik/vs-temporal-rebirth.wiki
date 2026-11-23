# Commands and Permissions

Everything is under `/rebirth`. The command needs the `chat` privilege, which every player has. The server console may use everything.

## Commands

| Command | Who | What it does |
|---|---|---|
| `/rebirth lives` | any player | Shows your lives left (or that the world has unlimited lives). |
| `/rebirth ghosts` | anyone | Lists players who are out of lives: when they died and when they return, "has no time limit", or "on the way back". |
| `/rebirth target <player>` | any player | Chooses whom your next [ritual](Rituals) brings back. The player must be out of lives and not you. |
| `/rebirth revive <player>` | `Admin.AllowRevive` + `temporalrebirth.revive` | Brings a player back before their time, to the place `Return.At` says, even if they are offline or banned by the mod. A player with 0 lives who is still alive gets lives back (`Return.Lives`, at least 1). |
| `/rebirth setlives <player> <0-1000>` | `Admin.AllowSetLives` + `temporalrebirth.setlives` | Sets lives left exactly. The player must be online. More than 0 brings a player who is out of lives back with that number. Refused in a world with unlimited lives. |
| `/rebirth preset` | anyone | Lists the presets with a one-line description. |
| `/rebirth preset <name>` | `Admin.AllowEdit` + `temporalrebirth.edit` | Applies a preset ([Presets](Presets#using-a-preset)). |
| `/rebirth config` or `/rebirth config show` | anyone | Lists every setting and its value (messages only if you set a custom text). |
| `/rebirth config <setting>` | anyone | Shows one setting. |
| `/rebirth config <setting> <value>` | `Admin.AllowEdit` + `temporalrebirth.edit` | Changes one setting and writes the file. Booleans accept `true/false`, `on/off`, `yes/no`, `1/0`. `""` sets a message back to the mod's own text. `Admin.*` settings can only be changed in the file. |
| `/rebirth import <code>` | `Admin.AllowEdit` + `temporalrebirth.edit` | Uses a code from the [configurator](Configuration#rebirth-import) and lists the changes. |
| `/rebirth point set <start\|return\|ritual>` | `Admin.AllowPoints` + `temporalrebirth.points` | Marks the place where you stand. Needs a player, not the console. |
| `/rebirth point clear <start\|return\|ritual>` | `Admin.AllowPoints` + `temporalrebirth.points` | Removes a marked place. |
| `/rebirth point show` | anyone | Shows the three places. |

Changes made by `preset`, `config` and `import` apply to deaths from then on, and the answer reminds you about missing marked places, a missing land-claim zone, or the missing Downed mod.

![Import and the change list](images/W18.gif)

Setting names (`<setting>`) are the keys in [Configuration](Configuration#full-reference), not case-sensitive.

## Privileges

Four privileges are registered, one per action group:

| Privilege | Switch in the file | Commands |
|---|---|---|
| `temporalrebirth.edit` | `Admin.AllowEdit` | `preset <name>`, `config <setting> <value>`, `import` |
| `temporalrebirth.points` | `Admin.AllowPoints` | `point set`, `point clear` |
| `temporalrebirth.revive` | `Admin.AllowRevive` | `revive` |
| `temporalrebirth.setlives` | `Admin.AllowSetLives` | `setlives` |

An action is allowed when **both** hold: the switch in the file is `true` (default), **and** the caller has the privilege or `controlserver` (admins). The server console is never limited.

A switch set to `false` turns the action off for everyone but the console, even for admins. The switches are **file only**; no command can change them, so an admin cannot lift their own limits. Viewing (`lives`, `ghosts`, `preset`, `config`, `point show`) always works.

To give a moderator role or a single player a privilege (the configurator writes these for you):

```
/role sumod privilege grant temporalrebirth.revive
/player Name privilege grant temporalrebirth.revive
```

and `revoke` instead of `grant` to take it back.

### Error answers

| Answer | Meaning |
|---|---|
| "You do not have permission to do this." | The caller lacks the privilege. |
| "This action is turned off in the server's config file." | The `Admin.Allow...` switch is `false`. |
| "<setting> can only be changed in the config file." | An `Admin.*` setting. |

## See also

[Configuration](Configuration) | [Rituals](Rituals) | [Lives](Lives)
