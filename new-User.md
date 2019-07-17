# new User($parms)

Up: [class User](https://github.com/jcobban/Genealogy/wiki/class-User)

The constructor for an instance of User takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('id' => integer)` specifies the unique numeric key of the existing record in the table that is to be used to initialize the new instance.  
* `array('username' => string)` specifies the unique user name key of the existing record in the table that is to be used to initialize the new instance.  
* `array('email' => string)` specifies the unique email address key of the existing record in the table that is to be used to initialize the new instance.  
* `array('username' => string, 'password' => string, 'email' => string)` creates a new instance of User.  The password value is hashed and stored in 'shapassword', the 'auth' field is set to 'pending', and an e-mail is sent to the user to authenticate. 



The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.  In particular if the supplied email address matches any already existing record an error message is added identifying the other user name.  If there are any such messages `$user->save()` will fail.

Next: [$user->getName()](https://github.com/jcobban/Genealogy/wiki/User::getName)
