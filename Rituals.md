# Rituals

A ritual brings back a friend who is out of lives, before the time runs out. You need a temporal gear.

![The last death, and the return: a ritual at a rift](images/M1.gif)

## Who can perform a ritual

You can perform a ritual if you are alive, you are not downed, and you are not out of lives. Ghosts, spectators, zombies and exiled players cannot.

## How to perform a ritual

1. Go to a place where rituals work. Your server decides where (see below).
2. Hold a temporal gear.
3. Hold the right mouse button on a block for 3.5 seconds.
4. The game uses up the gear. Your friend comes back. All players get a message.

At a ritual place the ritual replaces the normal action of the gear. The game does not set your spawn point.

If the ritual fails, you keep the gear. The game does not set your spawn point either. It fails if nobody is waiting, if you must choose a player first, or if the break for that player is not over.

## Where rituals work

Your server picks one of these:

| Where | What to do |
|---|---|
| At a rift | Stand near an active temporal rift. |
| Next to the player | Stand next to your friend. Your friend must be online. |
| At a marked place | Stand near a place that an admin marked. |
| Anywhere | First run `/rebirth target <player>`. Then use the gear. |
| Nowhere | Players cannot bring each other back. |

"Near" means within a set distance. The default is 8 blocks.

![At a rift](images/W15.gif)

![Next to the player](images/W16.gif)

![Anywhere, after /rebirth target](images/W17.gif)

## Choose your friend

Run `/rebirth ghosts` to see who is waiting. If one player waits, the ritual brings that player back. If more than one player waits, the game asks you to choose. Run `/rebirth target <player>` and use the gear again.

The game forgets your choice after the ritual, after the player returns, and when the server restarts.

You can choose a player who is out of lives and online. You can also choose a banned player, also when that player is offline. This depends on the server. See [Ban](Ban).

## Where the revived player appears

Your server picks one of these:

- next to you (two blocks from you),
- where the player is now,
- where the player died,
- at the spawn point of the player.

A banned or offline player appears at the next login.

By default the revived player appears next to you. A friend out of lives can then come to you from anywhere. Servers that do not want this choose another place.

## Break between rituals

Some servers set a break. You cannot bring back the same player again until the break is over. The game tells you when you can try again.

## For admins

Settings for rituals: [Settings Guide](Settings-Guide#rituals).
