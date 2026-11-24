# Commands and Permissions

This page is for server admins. Players: see [What happens when you die](What-Happens-When-You-Die).

All commands start with `/rebirth`. A player needs the `chat` privilege, which every player has. The server console can use every command.

## Commands

| Command | Who | Function |
|---|---|---|
| `/rebirth lives` | any player | Shows your lives left, or shows that the world has unlimited lives. |
| `/rebirth ghosts` | any player | Lists the players who are out of lives. For each player it shows when the player died and when the player returns. It can also show "has no time limit" or "on the way back". |
| `/rebirth target <player>` | any player | Chooses in advance the player that your next [ritual](Rituals) returns, so the choice window does not open. The player must be out of lives. You cannot choose yourself. |
| `/rebirth revive <player>` | `Admin.AllowRevive` + `temporalrebirth.revive` | Ends the penalty of a player early. The player goes to the place that `Return.At` sets. It also works for an offline player and for a player that the mod banned. A living player with 0 lives gets lives (`Return.Lives`, at least 1). |
| `/rebirth setlives <player> <0-1000>` | `Admin.AllowSetLives` + `temporalrebirth.setlives` | Sets the lives left. The player must be online. A value above 0 revives a player who is out of lives with that number of lives. The command is refused in a world with unlimited lives. |
| `/rebirth preset` | any player | Lists the presets with a short description. |
| `/rebirth preset <name>` | `Admin.AllowEdit` + `temporalrebirth.edit` | Applies a preset ([Presets](Presets#using-a-preset)). |
| `/rebirth config` or `/rebirth config show` | any player | Lists every setting and its value. A message appears only if you set your own text. |
| `/rebirth config <setting>` | any player | Shows one setting. |
| `/rebirth config <setting> <value>` | `Admin.AllowEdit` + `temporalrebirth.edit` | Changes one setting and writes the file. A boolean accepts `true/false`, `on/off`, `yes/no` and `1/0`. `""` resets a message to the text of the mod. The `Admin.*` settings can be changed only in the file. |
| `/rebirth import <code>` | `Admin.AllowEdit` + `temporalrebirth.edit` | Applies a code from the [configurator](Configuration#rebirth-import) and lists the changes. |
| `/rebirth point set <start\|return\|ritual>` | `Admin.AllowPoints` + `temporalrebirth.points` | Marks the place where you stand. A player must run it. The console cannot. |
| `/rebirth point clear <start\|return\|ritual>` | `Admin.AllowPoints` + `temporalrebirth.points` | Removes a marked place. |
| `/rebirth point show` | any player | Shows the three marked places. |

A change by `preset`, `config` or `import` applies to later deaths. The answer shows a reminder if a marked place, a land-claim zone or the Downed mod is missing.

![Import and the change list](images/W18.gif)

The `<setting>` names are the keys in [Configuration](Configuration#full-reference). They are not case-sensitive.

## Privileges

The mod registers four privileges. Each one belongs to a group of actions:

| Privilege | Switch in the file | Commands |
|---|---|---|
| `temporalrebirth.edit` | `Admin.AllowEdit` | `preset <name>`, `config <setting> <value>`, `import` |
| `temporalrebirth.points` | `Admin.AllowPoints` | `point set`, `point clear` |
| `temporalrebirth.revive` | `Admin.AllowRevive` | `revive` |
| `temporalrebirth.setlives` | `Admin.AllowSetLives` | `setlives` |

An action is allowed if **both** conditions are true:

- The switch in the file is `true` (the default).
- The caller has the privilege or the `controlserver` privilege (admins).

The server console has no limits.

A switch set to `false` turns the action off for everyone except the console, also for admins. Only the file can change the switches. No command changes them, so an admin cannot lift their own limits. The commands `lives`, `ghosts`, `preset`, `config` and `point show` always work.

To give a privilege to a role or to a player, run these commands. The configurator writes them for you.

```
/role sumod privilege grant temporalrebirth.revive
/player Name privilege grant temporalrebirth.revive
```

Use `revoke` instead of `grant` to remove the privilege.

### Error answers

| Answer | Cause |
|---|---|
| "You do not have permission to do this." | The caller does not have the privilege. |
| "This action is turned off in the server's config file." | The `Admin.Allow...` switch is `false`. |
| "<setting> can only be changed in the config file." | The setting is an `Admin.*` setting. |

## See also

[Configuration](Configuration) | [Rituals](Rituals) | [Lives](Lives)
