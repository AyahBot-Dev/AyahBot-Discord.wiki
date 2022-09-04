# Quran

AyahBot has great features for fetching quran with verse keys. You can fetch translated and arabic both ayahs or even one by one via AyahBot.

If you know the surah number and ayah number, you can easily get a verse_key. A verse_key is like:
`surah_number:ayah_number`
For example, For Surah Baqarah, 23rd ayah, the verse_key would be `2:23`.

Now, if you want to fetch translated and arabic ayah both together, you may use the [`quran`](#quran-1) command.
If you just want to fetch the arabic one, you may use the [`aquran`](#aquran) command, or if just the translation, you can use the [`tquran`](#tquran) command.

### `quran`

You can fetch both translations and arabic ones via `quran` command. The default translation is `hilali` is you haven't configured one (If you want to configure one to be default for your server, then check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)). You can see all the list of translations [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Translations).
You can type `quran` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah quran <verse_key> <translation_key>`

_Note that the first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)._

For example, if you want to fetch Surah Baqarah, 23rd ayah, with default translation, you can type: `!ayah quran 2:23`.
If you want to use any other, just type its translation code after the last space, like this: `!ayah quran 2:23 haleem`.

### `aquran`

You can also fetch only arabic ayahs via `aquran` command. You can type `aquran` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah aquran <verse_key>`

_Note that the first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)_

For example, if you want to fetch only arabic version of Surah Baqarah, 23rd ayah, you can type: `!ayah aquran 2:23`.

### `tquran`

You can fetch only translations via `tquran` command. The default translation is `hilali` is you haven't configured one (If you want to configure one to be default for your server, then check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)). You can see all the list of translations [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Translations).
You can type `tquran` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah tquran <verse_key> <translation_key>`

_Note that the first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)._

For example, if you want to fetch Surah Baqarah, 23rd ayah, with default translation, you can type: `!ayah tquran 2:23`.
If you want to use any other, just type its translation code after the last space, like this: `!ayah tquran 2:23 haleem`.

If you have any other queries regarding these, please don't hesitate to contact us at [the.official.ayahbot@gamil.com](mailto:the.official.ayahbot@gmail.com) or knock us at our Discord ID (AyahBot-Dev#9646)
