# Random

AyahBot has great features for fetching random ayahs. You can fetch random ayahs with both translations and arabic or only arabic or only translations.

If you want to fetch translated and arabic ayah both together, you may use the [`rquran`](#rquran) command.
If you just want to fetch the arabic one, you may use the [`raquran`](#raquran) command, or if just the translation, you can use the [`rtquran`](#rtquran) command.

Permissions required to run these commands:

- User doesn't need any special permission
- Bot needs:
  - Read Messages (Only needed for text commands)
  - View Channel
  - Embed Links

### `rquran`

You can fetch random quran ayah with both trandlations and arabic. The default translation is `hilali` is you haven't configured one (If you want to configure one to be default for your server, then check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#qdefault)). You can see all the list of translations [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Translations).
You can type `rquran` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
(using slash command): `/rquran <translation_key>`, (using text command): `!ayah rquran <translation_key>`

_Note that you can still use text commands. But they are temporary and subject to changes. And that's why we recommend using slash commands. The first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#prefix)._

For example, you you want to fetch an random ayah with default translation, you can type: `/rquran`.
If you want to use any other, just type its translation code with a space, like this: `/rquran haleem`.

### `raquran`

You can also fetch only arabic random ayahs via `raquran` command. You can type `raquran` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
(using slash command): `/raquran`, (using text command): `!ayah raquran`

_Note that you can still use text commands. But they are temporary and subject to changes. And that's why we recommend using slash commands. The first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#prefix)_

For example, if you want to fetch only arabic version of a random ayah, you can type: `/raquran`.

### `rtquran`

You can fetch random quran ayah with only translations. The default translation is `hilali` is you haven't configured one (If you want to configure one to be default for your server, then check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#qdefault)). You can see all the list of translations [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Translations).
You can type `rtquran` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
(using slash command): `/rtquran <translation_key>`, (using text command): `!ayah rtquran <translation_key>`

_Note that you can still use text commands. But they are temporary and subject to changes. And that's why we recommend using slash commands. The first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#prefix)._

For example, you you want to fetch an random ayah with default translation, you can type: `/rtquran`.
If you want to use any other, just type its translation code with a space, like this: `/rtquran haleem`.

If you have any other queries regarding these, please don't hesitate to contact us at [the.official.ayahbot@gamil.com](mailto:the.official.ayahbot@gmail.com) or knock us at our Discord ID (AyahBot-Dev#9646)
