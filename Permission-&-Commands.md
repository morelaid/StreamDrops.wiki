# General
In the following the possible permissions and commands that the plugin offers are named. Additionally, a short description of the command is given. The description should only show what the command does and not explain all functions or possibilities.

For all rights to all commands the following permission can be used "**sd.admin.sd**".

Roughly speaking, the permissions have already been set by the plugin by default, so that only changes have to be made here if necessary.


## Permission & Commands

| Permission  | Command  | Description | Default Permission  |
|---|---|---|:---:|
| sd.admin.sd  | all commands  | All commands of StreamingDrops can be used  | OP  |
| sd.admin.reload  | /sd reload (force)  | Reload the configuration files. Use force, when you changed the interval!  | OP  |
| sd.admin.sdpublic  | /sdpublic [message]  | Send a broadcast message without prefix  | OP  |
| sd.admin.sdprivate  | /sdprivate [player] <message>  | Send a private message without prefix  | OP  |
| sd.admin.help  | /sd help  | Shows the help menu to see all commands with a short explanation  | OP  |
| sd.admin.report  | /sd report  | Create a ".zip-file" with all important file for the support in your "StreamingDrops" folder  | OP  |
| sd.admin.info  | /sd info  | Shows some information and stats of the plugin  |  OP |
| sd.admin.give  | /drops test  | Manually triggers a drop for the streamer that uses this command  |  OP |
| sd.admin.dropsadd  | /sd dropsadd [command]  | Adds a new drop to the GeneralDrops list by command  | OP  |
| sd.admin.streamer.list  | /sd streamer list  | Shows all streamers where drops can be collected (also offline streamers)  | OP  |
| sd.admin.streamer.add  | /sd streamer add [twitch channel]  | Adds a new streamer to the AllowedStreamers  | OP  |
| sd.admin.streamer.remove  | /sd streamer remove <twitch channel>  | Removes a streamer of the list AllowedStreamers | OP  |
| sd.admin.twitch.show  | /sd twitch [player]  | Returns the connected Twitch account of another Minecraft player  | OP  |
| sd.admin.twitch.set  | /sd twitch [player] [new twitch channel]  | Set the link between a Minecraft player and a Twitch account  | OP  |
| sd.admin.currenttimer  | /drops [time(r)] | Shows the remaining time until the next automatic drop  | OP  |
| sd.admin.checkupdate  | /sd update  | Checks if there is a new update for StreamingDrops and if so, a download link is displayed  |  OP |
| sd.user.twitch  | /twitch [twich channel]  | This allows the player to view and change his own link to his Twitch Channel  | ALL  |
| sd.user.drops  | /drops  | Shows the explanation what a StreamingDrop / Drop is  | ALL  |
| sd.user.drops.info  | /drops info  | Shows how many drops the player has already received |  ALL |
| sd.user.online  | /online  | Shows on which streamers drops can currently be collected  |  ALL |
| sd.streamer.sdsettings | /sdsettings | Shows a menu for entering streamer specific settings. | OP |
| sd.streamer.viewers | /viewers | Shows all viewers of the current streamer, that can get drops | OP |
| sd.admin.sdtitle | /sdtitle [player] [message] | Shows a title message for the player | OP |
| sd.admin.sdaction | /sdaction [player] [message] | Shows a message in the players action bar | OP |
| sd.admin.randomdrop | /randomdrop [streamer] [twitch name] | Gives the Twitch viewer a random drop. If you want multiple Twitch viewers to receive a drop, you can use a simicolon after the Twitch name and specify the next name (/randomdrop TwitchStreamerName morelaid;whitys_welt;eisenfaustx) | OP |
| sd.admin.multirandomdrop | /multirandomdrop [streamer] [amount] | Gives random drops to X many viewers. The number of spectators who receive a drop is specified via the parameter | OP |

