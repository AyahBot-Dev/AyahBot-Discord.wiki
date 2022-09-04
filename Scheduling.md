# Scheduling

AyahBot has great features for scheduling daily ayahs and setting up time, timezones and channel for showing daily ayahs.

### `settings`

You can see your current server settings for AyahBot with `settings` command. You can actually see your server settings thoroughly with this command.
You can type `settings` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah settings`

_Note that the first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)._

For example. if you want to fetch settings for your server. you can just type `!ayah settings` and see `Quran Translations`, `Showing`, `Time`, `Channel` and `Timezone`.

_Note that `Showing` property here means actually what kind of ayah, Ayahbot will show daily (Translated, Arabic, or Both)._

### `timezone`

You can set your timezone via this `timezone` command. Actually setting timezone is a must to [schedule]() daily ayahs in your server. You can see the list of all timezones [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Timezones).
You can type `timezone` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah timezone <timezone>`

_Note that the first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)._

For example, if you want to set timezone for your server to `Europe/London`, just type: `!ayah timezone Europe/London`.

### `qdefault`

You can set the default translation to show for daily ayahs and quran and random ayah commands (when no translation provided with those commands) to a default translation. The default translation for your server is `hilali`, if you haven't changed it. You can see the list of all translations [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Translations). And if you want to revert it to default one, you can use `remove` or `hilali` as `translation_key`.

**Note that all these translations are from [quran.com](https://quran.com).**

You can type `qdefault` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah qdefault <translation_key>`

_Note that the first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...)._

For example if you want to set the default translation to `haleem`, you can type; `!ayah qdefault haleem` and if you want to revert that you can type: `!ayah qdefault remove` or `!ayah qdefault hilali`.

### `prefix`

You set custom prefix for your server with this `prefix` command. The default prefix for every server is `!ayah<space>` (Note that `<space>` here doesn't mean anything except a simple space). You can wasily change it with `prefix` command. You can even revert to the default by using `remove` as argument. _Note that quotes and backticks aren't allowed as prefixes._

You can type `prefix` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah prefix <prefix>`

_Note that if you have changed your prefix to anything else, use that instead of `!ayah<space>` here_

For example, if you want to change your server prefix for AyahBot to `!`, you can just type, `!ayah prefix !`

### `schedule`

You can schedule daily ayahs with `schedule` command. For that you need,

- A channel where you want AyahBot to send ayahs,
- A Time where AyahBot will send your ayahs (You will need to set your timezone from [here](#timezone) first),
- Choose whether you want only translated or only arabic or both,

When you're done with thinking and choosing these, you can use the `schedule` command to schedule daily ayahs. Also keep in mind that if you choose only translated or both in ayah_type, AyahBot will show default quran translation set or for your server `hilali` (You can set it for your server with [`qdefault`](#qdefault) command). You can type `schedule` command something like this in a text channel or thread where AyahBot is permitted to view channel and send embeds (also read message history if you are using text commands):
`!ayah schedule <channel_mention> <time_in_24hrs> <ayah_type>`

_Note that the first `!ayah<space>` is a prefix. You can easily change it to something else or even revert to this. For more on this, check [here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Scheduling.md#...). And `ayah_type` has 3 values, `translated`, `arabic` or `both`_

For example, if you want to get both arabic and translations in #channel everyday at 00:00 in your timezone, you can type `!ayah schedule #channel_mention 00:00 both`. Note that you can customize which translations you want to see.
