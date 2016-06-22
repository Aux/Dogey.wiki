These commands are available only to users with kick/ban/move permissions on users in the server.  

**{}** - Required parameter  
**[]** - Optional parameter  
**...** - Indicates a multi-word parameter.  
**||** - Specifies allowed parameters for the command.

##### General
- reason {text...}  
*Logs a reason for the user's most recent kick, ban, or silence.*

- kick {user}  
*Kicks the specified user.*

- ban {user} [duration]  
*Bans the specified user for an amount of time in minutes, or permanently if no duration is specified.*

- bans {user}  
*Shows the number of Dogey servers this user is banned from.*  

- silence {user} [duration]  
*Voice and text mute a user for an amount of time in minutes, or permanently if no duration is specified.*

##### Chat
- erase {user} [number of messages]  
*Clear a specific user's messages from the current channel.*

- clean {links|bots|files} [number of messages]  
*Remove messages that match the available parameters from the current channel.  
Links - Any message that contains a url.  
Bots - Any message sent by a bot account.  
Files - Any message that has an attached file.*  

