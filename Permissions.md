![Announcer Plus](https://i.imgur.com/C46OmJ6.png)

# Basic Commands:
* Basic commands to reload the plugin, get help or plugin version, or listing custom messages from the config files.
* If your permission plugin supports wildcards you can use `announcerplus.command.*` permission to give access to these basic commands:

<details open><summary>(Click to Close)</summary>

***
|  Command:                    | Required permissions:                           |  Description:                                   
|:------------------------------------|:------------------------------------------------|------------------------------------------------|
| /announcerplus help               | `announcerplus.command.help`                    | Use this command for help with Announcer Plus commands. Shows only help for commands user has permission for. |
| /announcerplus‎‎ about              | `announcerplus.command.about`                   | Sends the current plugin version.               |
| /announcerplus reload             | `announcerplus.command.reload`                  | Reloads all config files in the plugin.         |
| /announcerplus list               | `announcerplus.command.list`                    | Lists the messages in a message config.         |
<br>
<br>

</details>

# Auto-messages:
* List of auto-messages can be created in the form of config files. They are located in `/AnnouncerPlus/message-configs/`. 
* Please create new configs based on an included template. The name of the config file will be the suffix of the auto-message permission.

> **for example:** To make permission group receive auto-messages from `configname.conf`, give it `announcerplus.messages.configname` permission.
To prevent the group from receiving auto-messages while they are AFK, use `announcerplus.messages.configname.afk` permission.

<details open><summary>(Click to Close)</summary>

***
| Required permissions:                      |  Description:                              |
|:------------------------------------------------|:------------------------------------------------|
| `announcerplus.messages.configname`             | Permission node based of your custom config file name that contains your custom messages, |
| `announcerplus.messages.configname.afk`         | To assign quit messages to a player/group, use the announcerplus.quit.configname permissions. |
<br>
<br>

</details>

# Custom Join/Quit Messages:

Join/Quit message permissions:
To assign join/quit messages to a player/group use the `announcerplus.join.configname` and `announcerplus.quit.configname` permissions
> For example: to make a group receive and join/quit messages, give it `announcerplus.join.default` and `announcerplus.quit.default` permissions.

* For random Join/Quit config selection, groups of join/quit configs may be created in `main.conf` and then assigned by the `announcerplus.raindomjoin.groupname` and `announcerplus.raindomquit.groupname` permissions. There is more detail in `main.conf` 

<details open><summary>(Click to Close)</summary>

***
| Required permissions:                       |  Description:                              |
|:------------------------------------------------|:------------------------------------------------|
| `announcerplus.join.configname`                 | To assign join messages to a player/group, use the announcerplus.join.configname permissions.  |
| `announcerplus.quit.configname`                 | To assign quit messages to a player/group, use the announcerplus.quit.configname permissions. |
<br>
<br>

</details>

# Send, Broadcast, and Parse Commands:
* use these commands to send Broadcasts, Messages, Titles, Action Bars, Boss Bars, and Toasts to worlds or players using commands. This is especially useful with use of other plugins or specific tasks.
* if your permission plugin supports wildcards, you can set `announcerplus.command.send.*`, `announcerplus.command.broadcast.*` `announcerplus.command.broadcast.*` respectively to get permission to these categories of sub nodes.

<details open><summary>(Click to Close)</summary>

***
* If your permission plugin supports wildcards you can use `announcerplus.send.*` to give permission to the broadcast commands usage.

|   Send commands:                | Required permissions:                       |  Description:   |                                
|:------------------------------------|:------------------------------------------------|:--------------------------------|
| /announcerplus send               | `announcerplus.command.send.chat`               | Use this command to manually send a message to players. |
| /announcerplus sendtoast          | `announcerplus.command.send.toast`              | Send toast message to player. |
| /announcerplus sendtitle          | `announcerplus.command.send.title`              | Send title message to player. |
| /announcerplus sendactionbar      | `announcerplus.command.send.actionbar`          | Send actionbar message to player. |
| /announcerplus sendbossbar        | `announcerplus.command.send.bossbar`            | Send bossbar message to player. |
<br>

* If your permission plugin supports wildcards you can use `announcerplus.broadcast.*` to give permission to the broadcast commands usage.

|   Broadcast commands:           | Required permissions:                      |  Description:                              |
|:------------------------------------|:------------------------------------------------|:------------------------------------------------|      
| /announcerplus broadcast          | `announcerplus.command.broadcast.chat`          | Use this command to manually broadcast a message with the same parsing (placeholders, formatting, etc.) as in the configs.
| /announcerplus broadcasttoast     | `announcerplus.command.broadcast.toast`         | Broadcast toast message everyone.
| /announcerplus broadcasttitle     | `announcerplus.command.broadcast.title`         | Broadcast title message everyone.
| /announcerplus broadcastactionbar | `announcerplus.command.broadcast.actionbar`     | Broadcast actionbar message to everyone.
| /announcerplus broadcastbossbar   | `announcerplus.command.broadcast.bossbar`       | Broadcast bossbar message to everyone.
<br>

* If your permission plugin supports wildcards you can use `announcerplus.parse.*` to give permission to the broadcast commands usage.

|   Parse commands:              | Required permissions:                       |  Description: 
|:------------------------------------|:------------------------------------------------|:------------------------------------------------|                                  
| /announcerplus parse              | `announcerplus.command.parse.chat`              | Use this command to test parsing a message. Running this command will send back the parsed message.
| /announcerplus parsetoast        | `announcerplus.command.parse.toast`             | Use this command to test parsing a toast. Running this command will send back the parsed toast.
| /announcerplus parsetitle        | `announcerplus.command.parse.title`             | Use this command to test parsing a title. Running this command will send back the parsed title.
| /announcerplus parseactionbar     | `announcerplus.command.parse.actionbar`         | Use this command to test parsing a actionbar. Running this command will send back the parsed actionbar.
| /announcerplus parsebossbar      | `announcerplus.command.parse.bossbar`           | Use this command to test parsing a bossbar. Running this command will send back the parsed bossbar.
| /announcerplus parseanimation    | `announcerplus.command.parse.animation`         | Use this command to test parsing a text with animations. Running this command will display the animation as a title.

</details>