Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/Account.php)

This script implements the interface for account administration for a registered contributor to the web site.  This script is invoked by `method='get'` for initial display, in particular from the account link from the page menu.  It is re-invoked by `method='post'` if the user makes changes to the account settings.

When invoked by `method='get'` the only supported parameter is the language selection.

When invoked by `method='post'` it supports the following parameters:

| parameter      | description  |
| -------------- | ------------ |
| 'userid'       | the user name identifying the account       |
| 'password'     | the current password     |
| 'newpassword'  | a new password  |
| 'newpassword2' | repetition of new password |
| 'email'        | email address       |
| 'usemail'      | if present the User will accept e-mails from the site      |
| 'nohelp'       | if present the User does not wish to see popup help       |
| 'lang'         | the language selection         |

This script displays a dialog such as:

![Account Management Dialog](https://www.jamescobban.net/Images/AccountManagementDialog.png)

Next: [BlogPost.js](https://github.com/jcobban/Genealogy/wiki/TopLevel-BlogPost.js)

