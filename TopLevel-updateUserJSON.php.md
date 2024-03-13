Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/updateUserJSON.php)

This script provides the ability for a dynamic script to update an instance of [class User](https://github.com/jcobban/Genealogy/wiki/class-User).  This script is invoked by `method='post'` if the user makes changes to the account settings.

When invoked by `method='post'` it supports the following parameters:

| parameter      | description  |
| -------------- | ------------ |
| 'username'     | the user name identifying the account to be updated.      |
| 'password'     | new password generated for the user |
| 'email'        | the e-mail address to be associated with the username |
| 'cellphone'    | the mobile phone number to be associated with the username |
| 'from'         | If specified overrides the default e-mail address for the site, from which the e-mail is sent to the client |

This script is only invoked by an administrator from the script [Users.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-Users.php).

It outputs a response such as:

```
{"parms":
  {"username":"James Cobban",
   "password":"9GE!$^3TG^3Y",
   "newPassword":"",
   "newPassword2":"",
   "email":"",
   "from":"jamesalancobban@gmail.com"},
"mail":
  {"to":"jamescobban@jamescobban.net",
   "bcc":"BCC: ",
   "subject":"[JamesCobban.net] Password Reset for User James Cobban",
   "body":"The password on your account 'James Cobban' has been reset by the administrator to '9GE!$^3TG^3Y'.","result":false},
   "updated":
      {"username":"James Cobban",
       "email":"jamescobban@jamescobban.net",
       "cellphone":null,
       "auth":"blog,edit",
       "id":352,
       "options":9,
       "language":"en"},
   "cmd":""}
```

The tag with name 'id' represents the internal record number of the instance of [class User](https://github.com/jcobban/Genealogy/wiki/class-User).

Next: [UserInfo.js](https://github.com/jcobban/Genealogy/wiki/TopLevel-UserInfo.js)

