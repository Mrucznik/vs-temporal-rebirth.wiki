# Messages and Translations

The mod talks to players in their own language. Admins can replace any text.

## Languages

The shipped languages are **English** (`en`), **Polish** (`pl`), **German** (`de`) and **Russian** (`ru`). A player sees the mod's text in the language of their game client, and English if the language is not shipped. The config file's comments follow the **server's** language, with the same fallback. (The German and Russian texts were not proofread by native speakers.)

## Your own texts: `Messages.*`

Each `Messages.*` key replaces the mod's text for **everyone**, whatever their language. An empty text (the default) means "use the mod's own". In game, `/rebirth config Messages.Ghost ""` clears one.

Placeholders are written in braces and are checked when you save: a mistyped `{placeholder}` is refused, and a text can be at most 300 characters. Placeholders that a key does not list are not accepted.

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
| `Messages.RitualChoose` | `{players}` | More than one player is waiting: {players}. Choose with /rebirth target &lt;name>, then offer the gear again. |
| `Messages.RitualCooldown` | `{player}` `{time}` | {player} cannot be called back yet. Try again after: {time}. |
| `Messages.GearLives` | `{count}` `{lives}` | The gear binds you to this place. Lives: +{count}, {lives} in total. |
| `Messages.LivesFull` | `{lives}` | You already have {lives} lives; gears will not give you more. |
| `Messages.AnnounceOut` | `{player}` | {player} has lost their last life. |
| `Messages.AnnounceRitual` | `{caster}` `{player}` | {caster} brought {player} back to life. |
| `Messages.AnnounceReturned` | `{player}` | {player} has returned from beyond. |
<!-- /messages -->

Messages are grouped in the configurator as: losing all lives (`Ban`, `Ghost`, `Spectator`, `Zombie`, `Player`, `ReturnAt`, `NoReturn`, `TooFar`, `Timer`), return (`Returned`, `RevivedRitual`, `RevivedAdmin`), ritual (`RitualDone`, `RitualNobody`, `RitualChoose`, `RitualCooldown`), lives (`GearLives`, `LivesFull`) and announcements to everyone (`AnnounceOut`, `AnnounceRitual`, `AnnounceReturned`).

Tips:

- `Messages.Ban` should contain `{time}`, or the player will not know when they can come back. With `Time.Duration = forever` `{time}` becomes `-`.
- `Messages.Timer` is the text of the on-screen timer, `{time}` is the countdown.
- Announcements go to every player online; the others go to the player concerned (the ritual caster, the revived player...).

## Contributing a translation

The texts live in the mod repository, in `assets/temporalrebirth/lang/<code>.json` (the in-game texts, with positional arguments `{0}`, `{1}`...) and in `docs/configurator/i18n/<code>.js` (the web configurator and the comments written into the config file).

1. Copy `en.json` to `<code>.json` (for example `fr.json`) and translate the values. Keep the keys and the `{0}`, `{1}` placeholders and their order.
2. For the configurator, copy `docs/configurator/i18n/en.js` and translate it the same way.
3. Regenerate the config comments with `node test/configurator/i18n.mjs --write` (it also tells you what is missing).
4. Open a pull request, or an issue with the file attached, in the [GitHub repository](https://github.com/Mrucznik/vs-temporal-rebirth).

## See also

[Configuration](Configuration) | [Commands and Permissions](Commands-and-Permissions)
