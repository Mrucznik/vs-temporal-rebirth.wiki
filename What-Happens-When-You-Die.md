
The server sets the world's `playerlives`: the number of lives that everyone has at the start. This page shows what happens to you from a normal death to your return. Your server can change the details. The pages for [admins](Settings-Guide) list what it can change.

## The path

1. **You die and you have lives left.** You respawn as usual. The death screen shows how many lives you have left. See [Lives](Lives).
2. **You lose your last life.** The chat tells you when you come back and every way back your server allows (a friend's ritual, a rift). After a moment you become something else. By default you become a [ghost](Ghost). Your server can also make you a [drifter](Drifter), a [spectator](Spectator), a normal player in [exile](Exile), or [ban](Ban) you for a time. See [Afterlife Forms](Afterlife-Forms).
3. **You wait.** You must stay in one place. By default it is the area within 24 blocks of where you died. A timer at the top of the screen shows how long you wait. See [Coming back](Coming-Back).
4. **You come back.** This happens when the time runs out. A friend can bring you back sooner with a [ritual](Rituals). An admin can also bring you back.
5. **You play again.** By default you appear at your spawn point with one life.

## While you wait

- **You cannot leave your place.** You can walk or fly up to the edge. There the game stops you and shows a message. The edge is a thin barrier. It is hard to see from far away. It becomes visible when you get close.
- **If you die again, nothing changes.** A second death does not shorten or lengthen your wait. It does not cost a life. You rise again at your place and the timer continues.
- **You cannot perform a ritual.** Only a living player who still has lives can do that.
- **The wait is in real time.** It does not stop when you log out.

## If you log out

- **While you wait:** the timer keeps running, also while you are offline and while the server is off (a server can make it count only while you play). When you log in, you are in the same state as before. You stay where you were, if you were inside your place.
- **If the time ended while you were away:** your return starts when you log in.
- **If you are banned:** you cannot join until the time ends. After that you can join, and you return at once.
- **If a friend or an admin brought you back while you were offline:** you return when you log in.
- **If you die again within 15 seconds of getting up as a drifter or an exile:** the mod takes the place for deadly (lava, a fall, a monster's den) and moves you to your spawn point. Your place then stays around the spawn point. This only happens when your place is the place where you died (`Place.At` = `Body`). A later death leaves you where you were.
- **If your place is in the sea or in lava:** the game puts you at your spawn point.

## More

[Lives](Lives) | [Coming back](Coming-Back) | [Rituals](Rituals) | [FAQ](FAQ)
