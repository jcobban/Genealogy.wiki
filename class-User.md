# class User

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/User.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the User  table (Users).  Each entry in this table contains the description of a registered `User` of the site.

## Fields
This record presents the following fields:

| User              | description             | notes    |
| ----------------- | ----------------------- | -------- |
| 'username'        | username                | synonyms 'userid', 'name' |
| 'password'        | password                | only used by constructor and set |
| 'shapassword'     | secret hash of password |          |
| 'email'           | email address           |          |
| 'cellphone'       | mobile telephone number |          |
| 'auth'            | authorizations          |          |
| 'id'              | numeric internal id     |          |
| 'options'         | bit mask of User options                 |          |
| 'confirmid'       | temporary code used during User authentication |   |
| 'persistence'     | unique code generated for session persistence |  |
| 'language'        | User's preferred language of communication using BCP 47 notation | 'lang' |


## Constants
This class defines the following constants which control whether specific services are offered to this user:

| constant                  | description               | value |
| ------------------------- | ------------------------- | ----- |
| `User::OPT_USEMAIL_ON`    | user accepts emails       | 1 |
| `User::OPT_NOHELP_ON`     | do not display popup help | 2 |
| `User::OPT_RESERVED`      | reserved                  | 4 |

### Table of Contents
* [new User($parms)](https://github.com/jcobban/Genealogy/wiki/new-User)
* [$user->can($action)](https://github.com/jcobban/Genealogy/wiki/User::can)
* [$user->get($fieldUser)](https://github.com/jcobban/Genealogy/wiki/User::get)
* [$user->getId()](https://github.com/jcobban/Genealogy/wiki/User::getId)
* [$user->getName()](https://github.com/jcobban/Genealogy/wiki/User::getName)
* [$user->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/User::set)
* [$user->setPassword($value)](https://github.com/jcobban/Genealogy/wiki/User::setPassword)
* [$user->chkPassword($value,$persist)](https://github.com/jcobban/Genealogy/wiki/User::chkPassword)
* [$user->save($xml)](https://github.com/jcobban/Genealogy/wiki/User::save)

Next: [new User($parms)](https://github.com/jcobban/Genealogy/wiki/new-User)
