![Announcer Plus](https://i.imgur.com/C46OmJ6.png)
# Permission and Commands:
<p></p>
# Basic Commands:
* these are the basic commands to reload the plugin, getting help, printing plugin version and listing custom messsages in config files.
* If your permission plugin supports wildcards you can use `announcerplug.command.*` to get access to all commands that start with `announcerplug.command.*`.

|   Misc commands:                    | Required permissions:                           |  Description:                                   
|:------------------------------------|:------------------------------------------------|------------------------------------------------|
| /announcerplus help               | `announcerplus.command.help`                    | Use this command for help with Announcer Plus commands. Shows only help for commands user has permission for. |
| /announcerplus‎‎ about              | `announcerplus.command.about`                   | Sends the current plugin version.               |
| /announcerplus reload             | `announcerplus.command.reload`                  | Reloads all config files in the plugin.         |
| /announcerplus list               | `announcerplus.command.list`                    | Lists the messages in a message config.         |
<br>
<br>

# Auto-announcements permissions
* you can create your own automessage permission nodes based on config file names with custom messages you make
Join/Quit message permissions:
To assign join/quit messages to a player/group use the `announcerplus.join.configname` and `announcerplus.quit.configname` permissions
For example to assign the default included join/quit messages to everyone, give the default group the `announcerplus.join.default` and `announcerplus.quit.default` permissions.
For random Join/Quit config selection, groups of join/quit configs may be created in `main.conf` and then assigned by the `announcerplus.raindomjoin.groupname` and `announcerplus.raindomquit.groupname` permissions. There is more detail in `main.conf` 
* To set a player/group to receive broadcasts from a message config, use the `announcerplus.messages.configname` permission.
For example to make everyone receive the demo messages, give the default group the `announcerplus.messages.demo` permission.
To stop a player from receiving broadcasts while AFK use the `announcerplus.messages.configname.afk` permission.
For example to make no one get the demo messages while they are AFK give the default group the `announcerplus.messages.demo.afk` permission.


| Required permissions:                      |  Description:                              | | 
|:------------------------------------------------|:------------------------------------------------|:------------------------------------------------|
| `announcerplus.messages.configname`             | Permission node based of your custom config file name that contains your custom messages, |
| `announcerplus.messages.configname.afk`         | To assign quit messages to a player/group, use the announcerplus.quit.configname permissions. |
<br>
<br>

# Custom Join/Quit Messages permissions:

| Required permissions:                       |  Description:                              |   | 
|:------------------------------------------------|:------------------------------------------------|:------------------------------------------------|
| `announcerplus.join.configname`                 | To assign join messages to a player/group, use the announcerplus.join.configname permissions.  |
| `announcerplus.quit.configname`                 | To assign quit messages to a player/group, use the announcerplus.quit.configname permissions. |
<br>
<br>

# Send, Broadcast and Parse Commands:
* use these commands to send Broadcasts, Messages, Titles, Action Bars, Boss Bars, and Toasts to worlds or players using commands.
* if your permission plugin supports wildcards, you can set `announcerplus.command.send.*`, `announcerplus.command.broadcast.*` `announcerplus.command.broadcast.*` respectively to get permission to these categories of sub nodes.



|   Send commands:                | Required permissions:                       |  Description:   |                                
|:------------------------------------|:------------------------------------------------|:------------------------------------------------|
| /announcerplus send               | `announcerplus.command.send.chat`               | Use this command to manually send a message to players. |
| /announcerplus sendtoast          | `announcerplus.command.send.toast`              | Send toast message to player. |
| /announcerplus sendtitle          | `announcerplus.command.send.title`              | Send title message to player. |
| /announcerplus sendactionbar      | `announcerplus.command.send.actionbar`          | Send actionbar message to player. |
| /announcerplus sendbossbar        | `announcerplus.command.send.bossbar`            | Send bossbar message to player. |
<br>


|   Broadcast commands:           | Required permissions:                      |  Description:                              |
|:------------------------------------|:------------------------------------------------|:------------------------------------------------|      
| /announcerplus broadcast          | `announcerplus.command.broadcast.chat`          | Use this command to manually broadcast a message with the same parsing (placeholders, formatting, etc.) as in the configs.
| /announcerplus broadcasttoast     | `announcerplus.command.broadcast.toast`         | Broadcast toast message everyone.
| /announcerplus broadcasttitle     | `announcerplus.command.broadcast.title`         | Broadcast title message everyone.
| /announcerplus broadcastactionbar | `announcerplus.command.broadcast.actionbar`     | Broadcast actionbar message to everyone.
| /announcerplus broadcastbossbar   | `announcerplus.command.broadcast.bossbar`       | Broadcast bossbar message to everyone.
<br>


|   Parse commands:              | Required permissions:                       |  Description: 
|:------------------------------------|:------------------------------------------------|:------------------------------------------------|                                  
| /announcerplus parse              | `announcerplus.command.parse.chat`              | Use this command to test parsing a message. Running this command will send back the parsed message.
| /announcerplus parsetoast        | `announcerplus.command.parse.toast`             | Use this command to test parsing a toast. Running this command will send back the parsed toast.
| /announcerplus parsetitle        | `announcerplus.command.parse.title`             | Use this command to test parsing a title. Running this command will send back the parsed title.
| /announcerplus parseactionbar     | `announcerplus.command.parse.actionbar`         | Use this command to test parsing a actionbar. Running this command will send back the parsed actionbar.
| /announcerplus parsebossbar      | `announcerplus.command.parse.bossbar`           | Use this command to test parsing a bossbar. Running this command will send back the parsed bossbar.
| /announcerplus parseanimation    | `announcerplus.command.parse.animation`         | Use this command to test parsing a text with animations. Running this command will display the animation as a title.
