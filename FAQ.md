
## For players

**I lost my last life. What now?**
You become a ghost, or another form that your server sets. You wait, or a friend brings you back. See [What happens when you die](What-Happens-When-You-Die).

**I logged out as a ghost. Does the clock stop?**
Not by default. The time is real time. It continues while you are offline and while the server is stopped. If the time ended before you log in, you return when you log in. A server can turn off `Time.Offline`; then only your time in the game counts.

**Can I wait out the time by logging out?**
Yes, unless your server turned off `Time.Offline`. Then only the time in the game counts. A ban always runs out while you are away.

**What happens to my inventory when I lose the last life?**
The mod does not change it. The world's death rules apply to the death. The same rules apply to the death at the end of an exile.

**How do I bring back a friend?**
Perform a [ritual](Rituals). You need a temporal gear.

**My ritual did nothing.**
Check these points in this order:

1. You are alive, you are not downed, and you are not out of lives.
2. You hold a **temporal gear**. You hold the right mouse button on a block for the full 3.5 seconds.
3. You stand where rituals work on your server: near a rift, next to your friend, or near the marked place.
4. A player is waiting. Run `/rebirth ghosts`.
5. If a window opened, you clicked a player. Closing it keeps the gear.
6. The break for that player is over.

If the gear only set your spawn point, the game found no ritual place.

**Can a friend bring me back when I am banned?**
Yes, if your server allows it. See [Ban](Ban).

**I do not see ghosts.**
By default you see a wisp. You see the echo with the name only if you hold a temporal gear. Your server can hide ghosts. Nobody sees spectators. See [Ghost](Ghost).

**The timer is missing.**
One of these is true: your server turned the timer off, the time has no end, or you are banned.

**Why can I not leave my place?**
The server sets a place for players who are out of lives. At the edge a barrier stops you. See [What happens when you die](What-Happens-When-You-Die#while-you-wait).

**Why is the end of my health bar purple after I came back?**
Your server lets rifts bring players back for a piece of their maximum health (the `DontStarve` preset does). The purple part is the health you lost when you came back through a rift: alone, or with a friend's help without a gear. Offer a temporal gear to an active rift, looking at the rift, to get it back. See [Rituals](Rituals#rifts-take-health-and-give-it-back).

## For server admins

**The mod does nothing. Why?**
The world's `playerlives` is probably unlimited (a negative value). Run `/worldconfig playerlives 3` and restart the server. Also look in the log for "Lives, ghosts and rituals are DISABLED" ([Compatibility](Compatibility#game-updates)).

**Does the mod work in single player?**
Yes. The mod runs on both sides, so it loads in single player. Set `playerlives` in the world. In single player (also a world opened to LAN) the mod starts from the `DontStarve` preset: the ghost can come back alone at a rift, so nobody else is needed. A config file that already exists keeps its settings; run `/rebirth preset DontStarve` to switch (since 1.0.1). Do not use the `Ban` form in single player: a ban disconnects the player.

**I changed the preset. Why is a player still a ghost?**
The mod freezes form, place, time and return when a player loses the last life. A change applies to later deaths. To end the penalty of a player, run `/rebirth revive <player>`.

**How does an admin end a penalty?**
Run `/rebirth revive <player>`. It also works for offline players and for players that the mod banned. Or run `/rebirth setlives <player> <n>` with n above 0. The player must be online for `setlives`. Both commands need the privileges in [Commands and Permissions](Commands-and-Permissions).

**How do I test the mod without losing a real character?**
Use a spare account or character. `/rebirth setlives <player> 0` makes the next death the last. To take the last life at once, run `/rebirth setlives <player> 0` and then `/entity cmd <player> kill`.

**Can a friend use a ritual to teleport a player to the friend?**
Yes, with `Ritual.ReviveAt = Caster`, which the `Rift` and `Timeout` presets use. The default `Ghost` preset revives the player where the ghost is. You can also set `Ritual.CooldownHours`.

**Can a player get more lives than the limit?**
Yes. `Lives.Max` limits only gears. `/rebirth setlives` and `Return.Lives` can give more lives.

**To hold players on the server, what can I do?**
Players can wait out a penalty by logging out. Use a place with a barrier and the `Exile` form, or use a ban.

**Where do I report a bug or ask for a feature?**
Use the [GitHub issues](https://github.com/Mrucznik/vs-temporal-rebirth/issues).

## See also

[Home](Home) | [Lives](Lives) | [Rituals](Rituals) | [Configuration](Configuration)
