# FAQ

**The mod does nothing. Why?**
The world's `playerlives` is probably unlimited (a negative value). Run `/worldconfig playerlives 3` and restart the server. Also look in the log for "Lives, ghosts and rituals are DISABLED" ([Compatibility](Compatibility#game-updates)).

**Does the mod work in single player?**
Yes. The mod runs on both sides, so it loads in single player. Set `playerlives` in the world. Do not use the `Ban` form in single player: a ban disconnects the player. Nobody has tested this case.

**What happens to my inventory when I lose the last life?**
The mod does not change it. The world's death rules apply to the death. The same rules apply to the death at the end of an exile (`Return.DieAtEnd`).

**I logged out as a ghost. Does the clock stop?**
No. The time is real time. It continues while you are offline and while the server is stopped. If the time ended before you log in, the return starts at once ([Lifecycle](Lifecycle#logout-and-login-in-each-phase)).

**Can a player wait out the penalty by logging out?**
Yes, for every form. To keep players on the server, use a place with a barrier and a form such as `Player`, or use a ban.

**I changed the preset. Why is a player still a ghost?**
The mod freezes form, place, time and return when a player loses the last life. A change applies to later deaths. To end the penalty of a player, run `/rebirth revive <player>`.

**How does an admin end a penalty?**
Run `/rebirth revive <player>`. It also works for offline players and for players that the mod banned. Or run `/rebirth setlives <player> <n>` with n above 0. The player must be online for `setlives`. Both commands need the privileges in [Commands and Permissions](Commands-and-Permissions).

**How do I test the mod without losing a real character?**
Use a spare account or character. `/rebirth setlives <player> 0` makes the next death the last. To take the last life at once, run `/rebirth setlives <player> 0` and then `/entity cmd <player> kill`.

**My ritual did nothing.**
Check these points in this order:

1. You are alive, you are not downed, and you are not out of lives.
2. You hold a **temporal gear**. You hold the right mouse button on a block for the full 3.5 seconds.
3. You stand within `Ritual.Range` of a rift, of the player (`NearPlayer`) or of the marked ritual place.
4. A player is waiting (`/rebirth ghosts`).
5. With several waiting players, or with `Anywhere`, you ran `/rebirth target <player>` first.
6. The cooldown is over.

If the gear only set your spawn point, the mod found no ritual place ([Rituals](Rituals)).

**Can a friend revive a banned player?**
Yes. `Ritual.CanLiftBan` must be on (the default). `Ritual.Where` must be `Rift`, `FixedPlace` or `Anywhere`. The banned player can be offline. The player returns at the next login. `NearPlayer` cannot lift a ban.

**Can a friend use a ritual to teleport a player to the friend?**
Yes, with the default `Ritual.ReviveAt = Caster`. To prevent it, set `InPlace`, `Body` or `Spawn`. You can also set `Ritual.CooldownHours`.

**I do not see ghosts.**
By default other players see a wisp. They see the echo with the name only if they hold a temporal gear. `Ghost.Visible = Nobody` hides ghosts. Nobody sees spectators ([Ghost](Ghost)).

**The timer is missing.**
One of these is true: `Time.ShowTimer` is off, the time is `forever`, or the player is banned. The migration of a 0.6.x config turns the timer off.

**Can a player get more lives than the limit?**
Yes. `Lives.Max` limits only gears. `/rebirth setlives` and `Return.Lives` can give more lives.

**Where do I report a bug or ask for a feature?**
Use the [GitHub issues](https://github.com/Mrucznik/vs-temporal-rebirth/issues).

## See also

[Home](Home) | [Lives](Lives) | [Rituals](Rituals) | [Configuration](Configuration)
