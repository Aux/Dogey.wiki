An asterisk can be substituted for a permission node to give the user or role access to all child nodes for that permission. Prefixing a node with a '-' will revoke that specific permission from the user or role.  

##### Administration
| Node          | Permission       |
| ------------- |:----------------:|
| Admin.Kick    | !kick {user}     |
| Admin.Ban     | !ban {user}      |
| Admin.Mute    | !mute {user}     |
| Admin.Silence | !silence {user}  |
| Admin.Erase   | !erase {user}    |
| Admin.Clean   | !clean {user}    |

##### Custom
| Node            | Permission        |
| --------------- |:-----------------:|
| Custom.Execute  | !{custom}         |
| Custom.Create   | !create {command} |
| Custom.Delete   | !delete {command} |
| Custom.Add      | !{custom}.add {message} |
| Custom.Del      | !{custom}.del {message} |