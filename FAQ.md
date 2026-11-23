# FAQ

**The mod does nothing. Why?**
The world's `playerlives` is probably unlimited (negative). Set `/worldconfig playerlives 3` and restart. Also check the log for "Lives, ghosts and rituals are DISABLED" ([Compatibility](Compatibility#game-updates)).

**Does it work in single player?**
The mod runs on both sides, so it loads in single player (set `playerlives` in the world). Avoid the `Ban` form there: a ban disconnects the player. This case was not tested.

**What happens to my inventory when I lose the last life?**
The mod does not touch it. The world's own death rules apply to a death, and the same for the death at the end of an exile (`Return.DieAtEnd`).

**I logged out as a ghost. Does the clock stop?**
No. The time is real time and keeps running while you are offline, and even while the server is stopped. When you log in after it ended, you start returning at once ([Lifecycle](Lifecycle#logout-and-login-in-each-phase)).

**Can I wait out the penalty by logging out?**
Yes, that works for every form. If you want to hold players on the server, use a place with a leash and a form such as `Player`, or a ban.

**I changed the preset. Why is someone still a ghost?**
Form, place, time and return are frozen when a player loses the last life. A change applies to later deaths. Free the player with `/rebirth revive <player>`.

**How does an admin undo a penalty?**
`/rebirth revive <player>` (offline players too, and players banned by the mod), or `/rebirth setlives <player> <n>` with n above 0 (the player must be online). Both need the privileges in [Commands and Permissions](Commands-and-Permissions).

**How do I test it without losing a real character?**
Use a spare account or character. `/rebirth setlives <player> 0` makes the next death the last. To take the last life at once, then run `/entity cmd <player> kill`.

**My ritual did nothing.**
Check, in order: you are alive, not downed and not out of lives yourself; you hold a **temporal gear** and hold right click for the full 3.5 seconds on a block; you stand within `Ritual.Range` of a rift, of the player (`NearPlayer`) or of the marked ritual point; somebody is waiting (`/rebirth ghosts`); with several waiting or with `Anywhere`, you ran `/rebirth target <player>` first; the cooldown has passed. If it only set your spawn point, the mod saw no ritual site ([Rituals](Rituals)).

**Can a banned player be revived by a friend?**
Yes: `Ritual.CanLiftBan` (default on) with `Ritual.Where` set to `Rift`, `FixedPlace` or `Anywhere`. The banned player can be offline and returns when they log in. `NearPlayer` cannot lift a ban.

**Can a friend use the ritual to teleport someone to them?**
With the default `Ritual.ReviveAt = Caster`, yes. Use `InPlace`, `Body` or `Spawn` to prevent it, and optionally `Ritual.CooldownHours`.

**I do not see ghosts.**
By default others see a wisp, and the echo (with the name) only if you hold a temporal gear. `Ghost.Visible = Nobody` hides them; spectators are never shown ([Ghost](Ghost)).

**The timer is missing.**
`Time.ShowTimer` is off, or the time is `forever`, or the player is banned. Migrated 0.6.x configs turn it off.

**Can I get more lives than the limit by other means?**
`Lives.Max` limits only gears. `/rebirth setlives` and `Return.Lives` can give more.

**Where do I report a bug or ask for a feature?**
In the [GitHub issues](https://github.com/Mrucznik/vs-temporal-rebirth/issues).

## See also

[Home](Home) | [Lives](Lives) | [Rituals](Rituals) | [Configuration](Configuration)
