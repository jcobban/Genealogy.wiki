# $user->setPassword($password)

Up: [class User](https://github.com/jcobban/Genealogy/wiki/class-User)

This changes the value of the password.  It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $password | The new password. | 

The supplied password is converted into a salted hash value and that value is stored in the field `'shapassword'`.

Next: [$user->chkPassword($newpassword,$persist)](https://github.com/jcobban/Genealogy/wiki/User::chkPassword)
