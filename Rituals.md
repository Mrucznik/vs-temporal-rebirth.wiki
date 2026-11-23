# Rituals

A ritual is an action of a living player with a temporal gear. It ends the penalty of another player early.

![The last death, and the return: a ritual at a rift](images/M1.gif)

## How to perform a ritual

1. Go to a place where the ritual works. `Ritual.Where` sets the places.
2. Hold a temporal gear. Hold the right mouse button on a block for **3.5 seconds**. This is the game's "set respawn point" action with a gear. At a ritual place the mod performs the ritual **instead** of setting the spawn point.
3. The mod uses up the gear and returns the player. Everyone receives `Messages.AnnounceRitual`.

The caster must be a living player in survival or creative mode. The caster must not be out of lives and must not be downed. A ghost, a spectator, a zombie and a player in exile cannot perform a ritual. A gear in their hand does nothing.

If the ritual fails (nobody is waiting, you must choose a player, or a cooldown is active), **the mod keeps the gear**. It does not change the spawn point.

## Where a ritual works: `Ritual.Where`

| Value | Where the caster stands | Who returns |
|---|---|---|
| `Disabled` | Rituals are off. | Nobody. |
| `Rift` | Within `Ritual.Range` blocks of an active temporal rift. Rifts must be on in the world. They are on by default. | The waiting player. If only one player waits, the choice is automatic. Otherwise the caster chooses. |
| `NearPlayer` | Within `Ritual.Range` blocks of the player. The player must be online. | The nearest player. If nobody is in range, the gear works as usual. |
| `FixedPlace` | Within `Ritual.Range` blocks of the place that `/rebirth point set ritual` marked. | Same as `Rift`. |
| `Anywhere` | Anywhere. First run `/rebirth target <player>`. | The chosen player. Without a choice, the gear works as usual. |

![At a rift](images/W15.gif)

![Near the player](images/W16.gif)

![Anywhere, after /rebirth target](images/W17.gif)

### Choosing the player

`/rebirth ghosts` lists the waiting players. If more than one player is available, the ritual fails with `Messages.RitualChoose`. Run `/rebirth target <player>` and use the gear again. The mod forgets the choice after the ritual, after the penalty of the player ends, and after a server restart. With `Anywhere` you must always choose.

These players can be chosen:

- Players who are out of lives and **online** (forms Ghost, Spectator, Zombie, Player).
- **Banned** players, also when they are offline, if `Ritual.CanLiftBan` is on. See [Ban](Ban).

## After the ritual

- `Ritual.ReviveAt` sets where the revived player appears:
  - `Caster`: two blocks from the caster, in the direction of the block that the caster used the gear on. The place is on free ground and never inside the caster.
  - `InPlace`: where the player is now, at the nearest safe point on the ground. There is no teleport.
  - `Body`: the place of death.
  - `Spawn`: the spawn point of the player.
  - For a banned or offline player, this happens at the next login.
- `Ritual.CooldownHours` is the break before a ritual can revive **the same player** again. `0` means no break. If the caster tries too early, `Messages.RitualCooldown` shows when the caster can try again.
- The revived player gets `Return.Lives`, `Return.HealthPercent` and `Return.SatietyPercent`, as for every return. See [Time and Return](Time-and-Return).

Warning: `Caster` works as a teleport to a friend. A friend who is out of lives can be brought to the caster from any place. `Caster` is the default. To prevent this, use `InPlace`, `Body` or `Spawn`, and set a cooldown.

<!-- settings: Ritual.Where, Ritual.Range, Ritual.ReviveAt, Ritual.CooldownHours, Ritual.CanLiftBan -->
| Key | Values | Default | Presets that change it |
|---|---|---|---|
| `Ritual.Where` | `Disabled`, `Rift`, `NearPlayer`, `FixedPlace`, `Anywhere` | `Rift` | Rescue: `Anywhere`; Undead: `NearPlayer`; Exile: `Disabled`; Hardcore: `Disabled` |
| `Ritual.Range` | whole number 1…256 | `8` | — |
| `Ritual.ReviveAt` | `Caster`, `InPlace`, `Body`, `Spawn` | `Caster` | Undead: `InPlace` |
| `Ritual.CooldownHours` | number 0…8760; `0` = no break | `0` | — |
| `Ritual.CanLiftBan` | `true`, `false` | `true` | — |
<!-- /settings -->

The mod reads ritual settings at the time of use. A change applies to rituals at once. Form, place, time and return settings are frozen at death.

## Edge cases

- With `Rift`, only active rifts count. A rift that has disappeared is not a ritual place. If nobody waits at a ritual place, the caster gets `Messages.RitualNobody` and keeps the gear.
- With `Anywhere` and no valid target, the gear does the vanilla action: it sets the spawn point and gives lives.
- A downed player cannot perform a ritual. See [Compatibility](Compatibility#downed).
- Related messages: `Messages.RitualDone` (to the caster), `Messages.RitualNobody`, `Messages.RitualChoose`, `Messages.RitualCooldown`, `Messages.RevivedRitual` (to the revived player).

## See also

[Ban](Ban) | [Lives](Lives) | [Commands and Permissions](Commands-and-Permissions) | [Lifecycle](Lifecycle)
