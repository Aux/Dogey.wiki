These commands are available only in the server they are created in.  

**{}** - Required parameter  
**[]** - Optional parameter  
**...** - Indicates a multi-word parameter  
**||** - Specifies allowed parameters for the command.  

##### General
- commands  
*Displays a list of all custom commands that are available on the current server.*  

- {custom} [index]  
*Returns a message randomly selected from the list of available messages for this command, or a specific message by index.*  

##### Management
- create {custom} [message...]  
*Create a new custom command, optionally specify the initial message for the command.*  

- delete {custom}  
*Permanently delete the custom command.* 

- {custom}.add {message...}  
*Add a new message to an existing custom command.*  

- {custom}.del {index}  
*Delete a message from an existing custom command at the specified index.*  

- {custom}.count  
*Returns the number of messages stored in this custom command*

- {custom}.created  
*Returns the date the command was created, and the user that created it.*