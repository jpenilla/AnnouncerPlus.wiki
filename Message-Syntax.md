> [MiniMessage](https://github.com/KyoriPowered/adventure-text-minimessage) is used to parse messages. Documentation on how to format messages can be found [here](https://docs.adventure.kyori.net/minimessage.html#format)
## Additional Syntax
> In addition to the MiniMessage syntax, AnnouncerPlus has it's own syntax.
### Centering Text
* To center text, prefix the message with ```<center>```

![Example Centered Text](https://i.imgur.com/4Fil3yZ.png)
### Placeholders
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholders can be used normally, i.e. ```<rainbow>%player_name%</rainbow>```
* Custom Placeholders may be set in main.conf, example:
```
custom-placeholders {
    myPlaceholder="[<rainbow>MyServer</rainbow>]"
    nick="%essentials_nickname%"
}
```
* And are used like so:
```{myPlaceholder} Welcome to the server<yellow>!```