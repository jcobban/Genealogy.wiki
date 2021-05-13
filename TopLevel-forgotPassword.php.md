Up: [Top Level Implementation](https://github.com/jcobban/Genealogy/wiki/Top-Level-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/forgotPassword.php)

This script sends an e-mail to the user to request confirmation of a request to reset the password.

When invoked by `method='post'` it supports the following parameters:

| parameter      | description  |
| -------------- | ------------ |
| 'userid'       | the user name identifying the account.  May also be specified as 'username'.       |
| 'email'        | override the e-mail address only if the account does not currently have an e-mail address.       |
| 'lang'         | the user's requested language of communication as an [IETF BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) code        |

This script is invoked from the [account management page](https://github.com/jcobban/Genealogy/wiki/TopLevel-Account.php)
 
Next: [genCountry.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-genCountry.php)

