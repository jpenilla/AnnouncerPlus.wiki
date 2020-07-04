# Message Syntax
> [MiniMessage](https://github.com/KyoriPowered/adventure-text-minimessage) is used to parse messages. Documentation on how to format messages can be found [here](https://github.com/KyoriPowered/adventure-docs/blob/feature/minimessage/source/minimessage.rst#format)
## Additional Syntax
In addition to the MiniMessage syntax, AnnouncerPlus has it's own syntax.
### Placeholders
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholders can be used normally, i.e. ```<rainbow>%player_name%</rainbow>```
* Custom Placeholders may be set in config.yml, example:
```yaml
placeholders:
  myPlaceholder: "<green>[<rainbow>MyServer]<reset>"
```
* And are used like so:
```{myPlaceholder} Welcome to the server<yellow>!```