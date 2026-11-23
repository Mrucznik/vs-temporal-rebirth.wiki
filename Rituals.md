# Rituals

A living player offers a temporal gear to bring back someone who is out of lives, before their time is up.

![The last death, and the way back: a ritual at a rift](images/M1.gif)

## How to perform one

1. Stand where the ritual works (set by `Ritual.Where`).
2. Hold a temporal gear and **hold the right mouse button on a block for 3.5 seconds**. This is the same action as the game's "set respawn point" with a gear. At a ritual site the mod performs the ritual **instead** of setting the spawn point.
3. The gear is used up, the player is called back, and everyone is told (`Messages.AnnounceRitual`).

Who may perform one: a living player, in survival or creative mode, who is not out of lives and not downed. A ghost, spectator, zombie or exiled player cannot, and a gear in their hand does nothing.

If the ritual fails (nobody waits, you must choose, a cooldown), **the gear is kept**, and the spawn point is not changed either.

## Where it works: `Ritual.Where`

| Value | Where you stand | Who is revived |
|---|---|---|
| `Disabled` | rituals are off | nobody |
| `Rift` | within `Ritual.Range` blocks of an active temporal rift (rifts must be enabled in the world, they are by default) | the waiting player: automatically if only one waits, else you choose |
| `NearPlayer` | within `Ritual.Range` blocks of the player (who must be online) | the nearest one. With nobody in range a gear works as usual. |
| `FixedPlace` | within `Ritual.Range` blocks of the place marked with `/rebirth point set ritual` | as `Rift` |
| `Anywhere` | anywhere, but first `/rebirth target <player>` | the chosen player; without a choice a gear works as usual |

![At a rift](images/W15.gif)

![Near the player](images/W16.gif)

![Anywhere, after /rebirth target](images/W17.gif)

### Choosing the player

`/rebirth ghosts` lists those who wait. When more than one is available, the ritual refuses with `Messages.RitualChoose` and asks you to run `/rebirth target <player>` and offer the gear again. The choice is forgotten after the ritual, when the player's penalty ends, and at a server restart. With `Anywhere` you always have to choose.

Candidates are: players who are out of lives and **online** (Ghost, Spectator, Zombie, Player forms), and **banned** players even when offline, if `Ritual.CanLiftBan` is on. See [Ban](Ban).

## After the ritual

- `Ritual.ReviveAt` says where the revived player appears: `Caster` (two blocks from you, towards the block you used the gear on, on free ground; never inside you), `InPlace` (where they are, at the nearest safe spot on the ground, with no teleport), `Body` (where they died), `Spawn` (their spawn point). For a banned or offline player it happens at their next login.
- `Ritual.CooldownHours` is the break before **the same person** can be revived by a ritual again (`0` = none). If you try too early you are told when (`Messages.RitualCooldown`).
- The returned player has `Return.Lives`, `Return.HealthPercent` and `Return.SatietyPercent` as for any return ([Time and Return](Time-and-Return)).

Warning: `Caster` works as a teleport to a friend, so a friend who is out of lives can be brought to you from anywhere. It is the default. Use `InPlace`, `Body` or `Spawn` and a cooldown if that is unwanted.

<!-- settings: Ritual.Where, Ritual.Range, Ritual.ReviveAt, Ritual.CooldownHours, Ritual.CanLiftBan -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Ritual.Where` | `Disabled`, `Rift`, `NearPlayer`, `FixedPlace`, `Anywhere` | `Rift` | Rescue: `Anywhere`; Undead: `NearPlayer`; Exile: `Disabled`; Hardcore: `Disabled` |
| `Ritual.Range` | whole number 1…256 | `8` | — |
| `Ritual.ReviveAt` | `Caster`, `InPlace`, `Body`, `Spawn` | `Caster` | Undead: `InPlace` |
| `Ritual.CooldownHours` | number 0…8760; `0` = no break | `0` | — |
| `Ritual.CanLiftBan` | `true`, `false` | `true` | — |
<!-- /settings -->

Ritual settings are read live: a change applies to rituals at once, unlike form, place, time and return, which are frozen at death.

## Edge cases

- Under `Rift` only rifts that are currently active count; a rift that has faded away is not a ritual site. At a site with nobody to revive you get `Messages.RitualNobody` and keep the gear.
- With `Anywhere` and no valid target, the gear does the vanilla thing (sets the spawn point and gives lives).
- A downed player cannot perform a ritual ([Compatibility](Compatibility#downed)).
- Messages: `Messages.RitualDone` (to you), `Messages.RitualNobody`, `Messages.RitualChoose`, `Messages.RitualCooldown`, `Messages.RevivedRitual` (to the revived player).

## See also

[Ban](Ban) | [Lives](Lives) | [Commands and Permissions](Commands-and-Permissions) | [Lifecycle](Lifecycle)
