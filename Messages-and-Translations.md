# Messages and Translations

This page is for server admins. Players: see [What happens when you die](What-Happens-When-You-Die).

The mod shows its texts in the language of the player. An admin can replace each text.

## Languages

The mod includes **English** (`en`), **Polish** (`pl`), **German** (`de`) and **Russian** (`ru`). A player sees the texts in the language of the game client. If the mod does not include that language, the player sees English. The comments in the config file use the language of the **server**, with the same fallback. Native speakers did not proofread the German and Russian texts.

## Your own texts: `Messages.*`

Each `Messages.*` key replaces the text of the mod for **all players**, in every language. An empty text (the default) means that the mod uses its own text. In game, `/rebirth config Messages.Ghost ""` clears one text.

A placeholder is a name in braces, for example `{time}`. The mod checks placeholders when you save a text. It refuses a text with a misspelled placeholder, and a text with a placeholder that the key does not list. A text can have at most 300 characters.

### Keys

<!-- messages -->
| Key | Placeholders | Built-in text (English) |
|---|---|---|
| `Messages.Ban` | `{time}` `{player}` | You are out of lives. You can return: {time}. |
| `Messages.Ghost` | `{player}` | Your last life is spent. You linger as a ghost, watching the world you left. |
| `Messages.Spectator` | `{player}` | Your last life is spent. All you can do now is watch. |
| `Messages.Zombie` | `{player}` | Your last life is spent, yet the body keeps walking. |
| `Messages.Player` | `{player}` | Your last life is spent. For a while, this is where you stay. |
| `Messages.ReturnAt` | `{time}` | You will return to life: {time}. |
| `Messages.NoReturn` | none | Time will not set you free. |
| `Messages.TooFar` | none | Something holds you here. You cannot go any farther. |
| `Messages.Timer` | `{time}` | Back in {time} |
| `Messages.Returned` | `{player}` | You have returned from beyond. |
| `Messages.RevivedRitual` | `{caster}` `{player}` | {caster} offered a temporal gear. You are alive again. |
| `Messages.RevivedAdmin` | `{player}` | An unseen hand pulls you back into the world. |
| `Messages.RitualDone` | `{player}` | The gear shatters. {player} will walk again. |
| `Messages.RitualNobody` | none | Silence. Nobody is waiting to come back. |
| `Messages.RitualChoose` | `{players}` | More than one player is waiting: {players}. Choose with /rebirth target &lt;name>, then offer the gear again. Not sent since 0.10: a window replaced it. |
| `Messages.RitualCooldown` | `{player}` `{time}` | {player} cannot be called back yet. Try again after: {time}. |
| `Messages.GearLives` | `{count}` `{lives}` | The gear binds you to this place. Lives: +{count}, {lives} in total. |
| `Messages.LivesFull` | `{lives}` | You already have {lives} lives; gears will not give you more. |
| `Messages.AnnounceOut` | `{player}` | {player} has lost their last life. |
| `Messages.AnnounceRitual` | `{caster}` `{player}` | {caster} brought {player} back to life. |
| `Messages.AnnounceReturned` | `{player}` | {player} has returned from beyond. |
<!-- /messages -->

The configurator groups the messages:

- Loss of all lives: `Ban`, `Ghost`, `Spectator`, `Zombie`, `Player`, `ReturnAt`, `NoReturn`, `TooFar`, `Timer`.
- Return: `Returned`, `RevivedRitual`, `RevivedAdmin`.
- Ritual: `RitualDone`, `RitualNobody`, `RitualChoose`, `RitualCooldown`.
- Lives: `GearLives`, `LivesFull`.
- Announcements to everyone: `AnnounceOut`, `AnnounceRitual`, `AnnounceReturned`.

Notes:

- `Messages.Ban` must contain `{time}`. Without it the player does not see when the ban ends. With `Time.Duration = forever`, `{time}` becomes `-`.
- `Messages.Timer` is the text of the timer on the screen. `{time}` is the countdown.
- An announcement goes to all online players. Other messages go only to the players that they concern (the caster, the revived player).

## Add a translation

The texts are in the mod repository:

- `assets/temporalrebirth/lang/<code>.json` has the texts in game. It uses the positional placeholders `{0}`, `{1}`.
- `docs/configurator/i18n/<code>.js` has the texts of the web configurator and the comments in the config file.

Steps:

1. Copy `en.json` to `<code>.json` (for example `fr.json`). Translate the values. Keep the keys, the placeholders `{0}`, `{1}` and their order.
2. Copy `docs/configurator/i18n/en.js` and translate it in the same way.
3. Run `node test/configurator/i18n.mjs --write`. It regenerates the config comments and lists the missing texts.
4. Open a pull request, or an issue with the file attached, in the [GitHub repository](https://github.com/Mrucznik/vs-temporal-rebirth).

## See also

[Configuration](Configuration) | [Commands and Permissions](Commands-and-Permissions)
