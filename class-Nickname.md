# class Nickname

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Nickname.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Nickname  table (Nicknames).  Each entry in this table contains the description of a Nickname.  Each entry represents an alternate spelling of a  given name as it appears in original records.

## Fields
This record presents the following fields:

| NickName           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'nickname'    | name as it appears in documents      |  |
| 'prefix'      | prefix, or comma-list of prefices, used for searches      |  |
| 'givenname'   | "standard" spelling of the given name     |  |
| 'gender'      | gender        |  |

For example:

| field | value |
| ----- | ----- |
| nickname  | adelbert |
| prefix    | Ad,Ethel |
| givenname | Ethelbert |
| gender    | M |

This table is managed through the page [/FamilyTree/Nicknames.php](https://github.com/jcobban/Genealogy/wiki/FamilyTree-Nicknames.php).

### Table of Contents
* [new Nickname($parms)](https://github.com/jcobban/Genealogy/wiki/new-Nickname)
* [$nickname->getName($options)](https://github.com/jcobban/Genealogy/wiki/Nickname::getName)
* [$nickname->getPrefix()](https://github.com/jcobban/Genealogy/wiki/Nickname::getPrefix)

Next: [class Ocfa](https://github.com/jcobban/Genealogy/wiki/class-Ocfa)
