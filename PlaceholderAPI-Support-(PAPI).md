# General
Starting with version 3.0 of StreamingDrops the PlaceholderAPI (PAPI) has been added. This added more placeholders which can be used in other plugins that also support the placeholderAPI.

All placeholders must be written in lower case, otherwise they cannot be recognized.

## PlaceholderAPI
|Placeholder from PAPI   |  Description |
|---|---|
| %streamingdrops_nextdroptime%  | Shows the value in how many minutes the next automatic drop is triggered (Example: **56**). The value is always in **minutes**.| 
| %streamingdrops_twitch%  | Shows the connected Twitch Channel to which the player is connected.  |
| %streamingdrops_dropsamount%  | Shows how many different drops this player has already received from all supported streamers.  |
| %streamingdrops_topdropsprefix%  | Shows a prefix for the player with the most received drops. The prefix label can be changed in the settings.yml file.  |
| %streamingdrops_streamerlivetag%  | Shows a Live Tag if the streamer is currently live. The check takes place **every 5 minutes**. Only players/streamers that are entered **as streamers** in the "settings.yml" file will be considered.  |
| %streamingdrops_globallivetag%  | **All players** on the server will be considered, even those not listed as streamers for drops. This is also updated **every 5 minutes**.  |
| %streamingdrops_generaldropsamount%  |  Shows the number of possible drops in the "GeneralDrops" list |
| %streamingdrops_senddrops%  | Shows the number of all drops already distributed to players (total)  |

