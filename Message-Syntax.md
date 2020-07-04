# Message Syntax
> [MiniMessage](https://github.com/KyoriPowered/adventure-text-minimessage) is used to parse messages. Documentation on how to format messages can be found [here](https://github.com/KyoriPowered/adventure-docs/blob/feature/minimessage/source/minimessage.rst#format)
## Additional Syntax
> In addition to the MiniMessage syntax, AnnouncerPlus has it's own syntax.
### Centering Text
* To center text, prefix the message with ```<center>```

![Example Centered Text](https://i.imgur.com/4Fil3yZ.png)
### Placeholders
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholders can be used normally, i.e. ```<rainbow>%player_name%</rainbow>```
* Custom Placeholders may be set in config.yml, example:
```yaml
placeholders:
  myPlaceholder: "<green>[<rainbow>MyServer]<reset>"
```
* And are used like so:
```{myPlaceholder} Welcome to the server<yellow>!```
### [Prisma](https://www.spigotmc.org/resources/prisma.80713/) Support
* If Prisma is installed, custom color codes can be used like so:

```<color:&?>Color ? Text! <color:&x>Color x Text!</color:&x> Color ? Text!```
![Prisma Example](https://i.imgur.com/PAXAKHN.png)
* For info on how to set custom color codes with Prisma refer to the info on their Spigot Resource page [here](https://www.spigotmc.org/resources/prisma.80713/)