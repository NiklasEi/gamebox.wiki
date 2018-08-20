GameBox organizes messages, inventory titles and other Strings in language files. These files are located in the folder `language` inside the GameBox folder. Whcih file from the folder will be used to load the messages, can be configured in the configuration file with the option `langFile`.

Possible options are:
1. `langFile: default`
   * With this option set, the plugin will load messages from the `lang_en.yml` file **inside** the .jar file.
   * With this option set, messages are **not** configurable.
   * This is the default option.
2. `langFile: lang_xx.yml`
   * GameBox will use messages from the file `lang_xx.yml`
   * You can name your files whatever you want, customize default files are make your own ones.

## Missing messages

When you make your own langauge file and a plugin update introduces a new message, this message will be missing in your file. On startup GameBox will tell you about any modules (GameBox or any game) that have missing messages in their language files. To get more detailed information about the missing keys, run the *gba language* commands, as described in the plugin's output. 