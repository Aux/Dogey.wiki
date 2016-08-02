These commands are available only in the server they are created in.  

**{}** - Required parameter  
**[]** - Optional parameter  
**...** - Indicates a multi-word parameter  
**||** - Specifies allowed parameters for the command.  

##### General
- {custom} [index]  
*Returns a message randomly selected from the list of available messages for this command, or a specific message by index.*  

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