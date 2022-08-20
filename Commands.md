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

![image](https://user-images.githubusercontent.com/96742838/185728111-af7bedf8-641f-4354-a55b-cf55e20d60ab.png)

### `quran` command:

* Usage: `<prefix>quran <verse_key> <translation_name>`
* Parameters (Required): verse_key
* Parameters (Optional): translation_name

![image](https://user-images.githubusercontent.com/96742838/185728210-3176cca0-dc63-48f5-bf48-547c9c0a0433.png)

### `aquran` command:

* Usage: `<prefix>aquran <verse_key>`
* Parameters (Required): verse_key

![image](https://user-images.githubusercontent.com/96742838/185728152-23adc86d-6497-4b2b-95bd-dd91586dc3bd.png)

### `tquran` command:

* Usage: `<prefix>quran <verse_key> <translation_name>`
* Parameters (Required): verse_key
* Parameters (Optional): translation_name

![image](https://user-images.githubusercontent.com/96742838/185728225-ce87bce7-041c-4ddc-84a8-0c6b4ac49995.png)

### `rquran` command:

* Usage: `<prefix>rquran <translation_name>`
* Parameters (Optional): translation_name

![image](https://user-images.githubusercontent.com/96742838/185728253-7baffcb0-9d91-4b5c-999b-8604794e8368.png)

### `raquran` command:

* Usage: `<prefix>raquran`

![image](https://user-images.githubusercontent.com/96742838/185728280-61fd51ae-13a2-4ef3-beb0-143c585ae249.png)

### `rtquran` command:

* Usage: `<prefix>rtquran <translation_name>`
* Parameters (Optional): translation_name

![image](https://user-images.githubusercontent.com/96742838/185728288-97d0379c-31fc-4e55-9bd2-2b46e23e5901.png)

### `reload` command:

* Usage: `<prefix>reload <thing_to_reload>`
* Parameters (Optional): thing_to_reload (possible values: jobs, prefixes, quranTrs, slashes)
* **Owner Only command**

### `schedule` command:

* Usage: `<prefix>schedule <text_channel_mention> <time_in_24_hrs_format> <ayah_type>`
* Parameters (Required): text_channel_mention, time_in_24_hrs_format, ayah_type (ayah_type must be one of translated, arabic, both)
* **Guild Only Command**
* **Administrator Only command**

_Note that timezone must be set before you can use this command. See timezone command below_

![image](https://user-images.githubusercontent.com/96742838/185728311-9692b366-429f-4e39-8d1e-bf9f333eff41.png)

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

![image](https://user-images.githubusercontent.com/96742838/185728356-50e3ad48-0cf5-4db4-a52f-aae969c9b50c.png)
