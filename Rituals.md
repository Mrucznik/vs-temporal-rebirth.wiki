
A ritual brings back a friend who is out of lives, before the time runs out. You need a temporal gear. On some servers a rift can also bring a friend back without a gear, for a piece of their health; see [Rifts take health and give it back](#rifts-take-health-and-give-it-back).

## Who can perform a ritual

You can perform a ritual if you are alive, you are not downed, and you are not out of lives. Ghosts, spectators, drifters and exiled players cannot.

## How to perform a ritual

1. Take a temporal gear in your hand. The hint at the bottom of the screen tells you whether you can perform a ritual here: "Perform the ritual (2 waiting)" (next to a ghost: "Perform the ritual, looking at the ghost"), or why not (too far, a break, nobody to bring back). The gear's description in the inventory also says where rituals work on your server.
2. Go to a place where rituals work. Your server decides where (see below).
3. Hold the right mouse button for 3.5 seconds, on a block or, next to a ghost, looking at the ghost (also in the air). You hear a rising sound, see rust-coloured motes gather and a progress bar fill.
4. If more than one friend is waiting, a window opens. Click the friend you want to bring back.
5. The game uses up the gear. A flash and a bell end the ritual. Your friend comes back, turned towards you. All players get a message.

At a ritual place the ritual replaces the normal action of the gear. The game does not set your spawn point.

If the ritual cannot happen, it does not start: you keep the gear and the game tells you why. If you close the window, walk away or wait too long, you also keep the gear.

## Where rituals work

Your server picks one of these:

| Where | What to do |
|---|---|
| At a rift | Stand near an active temporal rift. |
| Next to the player | Stand next to your friend. Your friend must be online. |
| At a marked place | Stand near a place that an admin marked. |
| Anywhere | Use the gear anywhere and choose the friend in the window. |
| Nowhere | Players cannot bring each other back. |

"Near" means within a set distance. The default is 8 blocks.

## Choose your friend

Run `/rebirth ghosts` to see who is waiting. If one player waits, the ritual brings that player back. If more than one player waits, a window opens at the end of the ritual and you click one. Next to a player, the ritual brings back the one you look at; if several are near and you look at none, the window opens. You can also choose in advance with `/rebirth target <player>`; then the window does not open.

The game forgets your choice after the ritual, after the player returns, and when the server restarts.

You can choose a player who is out of lives and online. You can also choose a banned player, also when that player is offline. This depends on the server. See [Ban](Ban).

## Where the revived player appears

Your server picks one of these:

- next to you (two blocks from you),
- where the player is now,
- where the player died,
- at the spawn point of the player.

A banned or offline player appears at the next login.

By default the revived player stands up where they are. With the `Rift` preset they appear next to you, so a friend out of lives can come to you from anywhere.

## Break between rituals

Some servers set a break. You cannot bring back the same player again until the break is over. The game tells you when you can try again. Rituals from before the server switched the break on do not count.

## Rifts take health and give it back

Some servers (the `DontStarve` and `Drifter` presets, or the settings below) let rifts do more:

- **Without a gear:** stand at an active rift that your friend's ghost is at too, and hold the right mouse button with an empty hand (or anything but a gear). A line under the crosshair tells you when you can. Your friend comes back, but loses a piece of **maximum health for good**: 2 by default. You lose nothing. Servers can switch this way off and keep the rest (`Ritual.ByHand`); `DontStarve` does.
- **Alone:** a ghost that flies into an active rift and stays there for 5 seconds, or a drifter that walks into one, comes back to life by itself. A bar shows how far it is. It costs the same health.
- **The limit:** a revival for health must leave some maximum health (5 by default). A player with less comes back only by a ritual with a gear.
- **Buying it back:** look at an active rift and hold a temporal gear when nobody is waiting there. The hint says "Offer the gear to the rift, looking at it (+2 health)". The rift takes the gear, gives back as much health as one revival took, and stays open. The health bar marks the lost part in purple until then.

A ritual with a gear works as always and costs no health.

Settings: `Ritual.HealthCost`, `Ritual.HealthMin`, `Ritual.SelfAtRift` in the [Settings Guide](Settings-Guide#rituals).

## For admins

Settings for rituals: [Settings Guide](Settings-Guide#rituals).
