# $user->chkPassword($newpassword)

Up: [class User](https://github.com/jcobban/Genealogy/wiki/class-User)

This determines whether the supplied password matches that for the `User`.  It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $newpassword | The password value to check. | 

The supplied password string is converted into a hash value and that value is compared to the field `'shapassword'`.  If the two hash values match this returns `true`, otherwise it returns `false`.

Next: [$user->save($xml)](https://github.com/jcobban/Genealogy/wiki/User::save)
