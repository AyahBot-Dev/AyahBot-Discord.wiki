# Commands:

#### Defaults:

* prefix: `!ayah<space>`
* translation_name: `hilali` ([See all translations here](https://github.com/AyahBot-Dev/AyahBot-Discord/wiki/Translations))
* Use `remove` in prefix and qdefault to reset to defaults.

### `help` command:

*  Usage: `<prefix>help`
* Parameters (Optional): `quran`, `settings` or `random-utils`

![image](https://user-images.githubusercontent.com/96742838/172269930-cf2ec5cd-0678-4941-a51f-aca166a0cd95.png)

### `prefix` command:

* Usage: `<prefix>prefix <new_prefix>`
* Parameters (Required): `new_prefix | remove`
* **Guild Only command**
* **Administrator Only command**

![image](https://user-images.githubusercontent.com/96742838/172270535-97dd3127-6912-465b-b404-debe043f796f.png)

### `qdefault` command:

* Usage: `<prefix>qdefault <translation_name>`
* Parameters (Required): `translation_name | remove`
* **Guild Only command**
* **Administrator Only command**

![image](https://user-images.githubusercontent.com/96742838/172270731-d183bac9-0539-4064-8aab-6be6d9644251.png)

### `quran` command:

* Usage: `<prefix>quran <verse_key> <translation_name>`
* Parameters (Required): verse_key
* Parameters (Optional): translation_name

![image](https://user-images.githubusercontent.com/96742838/172270972-4b51ede0-6491-475c-84a9-38917c940e0d.png)

![image](https://user-images.githubusercontent.com/96742838/172270998-4aca6ada-31e8-4be6-80ea-5349022d7e2c.png)

### `rquran` command:

* Usage: `<prefix>random <translation_name>`
* Parameters (Optional): translation_name

![image](https://user-images.githubusercontent.com/96742838/172271316-14b65232-2a62-4838-945c-78b7cd95054e.png)

![image](https://user-images.githubusercontent.com/96742838/172271338-b9481373-3860-480c-a3fd-5b23a699635d.png)

### `reload` command:

* Usage: `<prefix>reload <thing_to_reload>`
* Parameters (Optional): thing_to_reload (possible values: jobs, prefixes, quranTrs, slashes)
* **Owner Only command**

### `schedule` command:

* Usage: `<prefix>schedule <text_channel_mention> <time_in_24_hrs_format>`
* Parameters (Required): text_channel_mention, time_in_24_hrs_format
* **Guild Only Command**
* **Administrator Only command**

_Note that timezone must be set before you can use this command. See timezone command below_

![image](https://user-images.githubusercontent.com/96742838/172271792-1b0b0a5a-2a59-4fd5-ac45-6f0f9bcca867.png)

### `settings` command:

* Usage: `<prefix>settings`
* **Guild Only command**

![image](https://user-images.githubusercontent.com/96742838/172272040-699651d2-109a-4d6b-a780-ded1a711c3e8.png)

### `shutdown` command:

* Usage: `<prefix>shutdown`
* **Owner Only command**

### `timezone` command:

* Usage: `<prefix>timezone <timezone>`
* Parameters (Required): timezone
* **Guild Only command**
* **Administrator Only command**

![image](https://user-images.githubusercontent.com/96742838/172272209-93e0bf54-1e1b-44a2-8e8f-da1cb02fb3a9.png)
