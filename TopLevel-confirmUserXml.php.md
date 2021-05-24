Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/confirmUserXml.php)

This script provides the ability for a dynamic script to update an instance of [class User](https://github.com/jcobban/Genealogy/wiki/class-User) from "pending" status to "blog,edit" authorization.  This script is invoked by `method='post'` if the user makes changes to the account settings.

When invoked by `method='post'` it supports the following parameters:

| parameter      | description  |
| -------------- | ------------ |
| 'clientid'     | the user name identifying the account to be updated.      |

This script is only invoked by an administrator from the script [Users.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-Users.php).
 
Next: [UserInfo.js](https://github.com/jcobban/Genealogy/wiki/TopLevel-UserInfo.js)

