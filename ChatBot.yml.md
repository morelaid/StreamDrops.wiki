# Overview of the ChatBot
  
The file "chatbot.yml" contains functions for the Twitch chat commands, so that all necessary setups can be performed here. The following explains the configuration file with examples and how it works.
  
## Requirements
Damit der Twitch Bot Nachrichten in deinen Twitch Chat schreibt, musst du einmalig einen Key zur Aktivierung angeben. Dies kannst du mit folgenden Schritten machen:  
1. Follow the first steps to add a new streamer and test StreamingDrops. You can find more information [here](https://github.com/morelaid/StreamDrops/wiki/Setup#how-to-set-up-streamingdrops)
2. Go to the Minecraft server as a streamer and enter the command "**/sdsettings**".
3. Now go to your Twitch chat as a broadcaster and enter the key that is shown to you in Minecraft. The key always starts with a question mark and is followed by a combination of numbers. This differs depending on the streamer.  
**Note:** You can show this key publicly, because only you can do something with the key. No other streamer or viewer can use it.
4. If the bot replies to you with the same message, the Twitch messages have been activated.
In the other case, please check if you wrote the code correctly.
  
![StreamingDrops - /sdsettings](https://cdn.discordapp.com/attachments/691311505655988244/907729382506889266/sdsettings.gif)
  
  
![StreamingDrops - Twitch message](https://cdn.discordapp.com/attachments/691311505655988244/952537251924033536/SteramingDrops_twitch_notifiction.gif)
  
  
  
## How to add or change twitch chat commands
  
**Description**
The value "drops" specifies the term which should be recognized for the recognition of the command after an "exclamation mark" (!). This means that with "!drops" the command will be recognized in Twitch Chat. If the command should be called "!test", this value should be set to "test".
  
**Example**
  
 * Line 2: **!drops**
 * Line 12: **!test**
  
![](https://cdn.discordapp.com/attachments/691311505655988244/899037825142501376/unknown.png)
  
  
  
## How to send mod announcement messages
Use `[*announcement*]` at the beginning of your message, to send a mod announcement message instead of a normal one

Example:  
  
![announcement configuration](https://cdn.discordapp.com/attachments/691311505655988244/984498720945078332/unknown.png)
![accouncement example message](https://cdn.discordapp.com/attachments/691311505655988244/984499087585996800/unknown.png)