These commands are available only in the server they are created in.  

**{}** - Required parameter  
**[]** - Optional parameter  
**...** - Indicates a multi-word parameter  
**||** - Specifies allowed parameters for the command.  

##### Management
- commands  
*Displays a list of all custom commands that are available on the current server.*  

- commands deleted|removed  
*Displays a list of commands that have been deleted in the past 7 days.*  

- commands restore {command}  
*Restore a recently deleted command (this will make the restorer the owner).*  

- commands find|search {text}  
*Displays a list of all custom commands that match the provided text.*  

- commands create|new {command} {message...}  
*Create a new custom command.*  

- commands delete|remove {command}  
*Deletes the specified custom command.*  

##### General
- {custom} [index]  
*Returns a randomly selected message from the list of available messages, or one that matches the specified index.*  

- {custom}.raw {index}  
*Returns the raw text version of the message at the specified index.* 

- {custom}.add {message...}  
*Add a new message to the command.* 

- {custom}.del {index}  
*Delete the message at the specified index.* 

- {custom}.info  
*Returns information about who, when, and where this command was created.* 

##### Available Tags
Command tags are not case sensitive.

| Tag              | Value                         | 
| ---------------- |:----------------------------- | 
| %usernick%       | The command user's nickname.  | 
| %username%       | The command user's real name. | 
| %userid%         | The command user's id.        | 
| %usernmtn%       | Mention the command user.     | 
| %channelname%    | The current channel's name.   |
| %channelid%      | The current channel's id.     | 
| %channelmention% | Mention the current channel.  | 
| %servername%     | The current server's name.    | 
| %serverid%       | The current server's id.      | 