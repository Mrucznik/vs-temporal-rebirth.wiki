# Lives

You start with the number of lives that your server sets. You can earn more lives with temporal gears. This page shows how.

![The lives limit from gears](images/W1.gif)

## How many lives do I have?

- Run `/rebirth lives`. The answer shows your lives left.
- The death screen also shows your lives left. The number includes the lives that you earned. If an admin changes your lives while the death screen is open, the number updates.
- If the world has unlimited lives, the answer says so. The mod then does nothing.

## Earn lives with a temporal gear

1. Hold a temporal gear.
2. Hold the right mouse button on a block for 3.5 seconds.
3. The game uses up the gear and moves your spawn point to that block. The mod gives you lives.

![Using a gear](images/M3.gif)

By default one gear gives one life. Your server can change this number. It can also set a maximum number of lives that you can get from gears. When you reach the maximum, you get a message and gears give nothing more. Admins can still give you more lives.

A gear gives no lives in these cases:

- You are out of lives.
- The block is a static translocator. The game repairs it instead.
- The server uses the gear as a [ritual](Rituals).

## What costs a life

By default every death costs one life. If your server uses the [Downed](Compatibility#downed) mod, it can count differently:

![Being downed takes a life](images/W2.gif)

- **Being downed costs a life.** With 3 lives you can be downed 3 times. The next fatal hit is your last. A death after a down costs nothing more.
- **Being downed costs a life, and a death costs all your lives.** An actual death ends all your lives at once.

![Bleeding out with lives left](images/W3-downs.gif)

![Bleeding out with no lives left](images/W3-final.gif)

Being downed while you are out of lives costs nothing. Ask your admin which rule your server uses.

## If you have 0 lives and you are still alive

This state is possible. Your next death is your last. An admin can put you in this state with a command.

## For admins

Settings for lives: [Settings Guide](Settings-Guide#lives).
