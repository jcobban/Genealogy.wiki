# class NickName

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/NickName.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the NickName  table (NickNames).  Each entry in this table contains the description of a NickName.  Each entry represents an alternate spelling of a  given name as it appears in original records.

## Fields
This record presents the following fields:

| NickName           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'idcr'         | key of record | |


## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |

### Table of Contents
* [new NickName($parms)](https://github.com/jcobban/Genealogy/wiki/new-NickName)
* [$nickName->getNickName()](https://github.com/jcobban/Genealogy/wiki/NickName::getNickName)
* [$nickName->get($fieldNickName)](https://github.com/jcobban/Genealogy/wiki/NickName::get)
* [$nickName->set($fieldNickName, $value)](https://github.com/jcobban/Genealogy/wiki/NickName::set)
* [$nickName->save($xml)](https://github.com/jcobban/Genealogy/wiki/NickName::delete)
* [$nickName->delete($xml)](https://github.com/jcobban/Genealogy/wiki/NickName::save)

Next: [new NickName($parms)](https://github.com/jcobban/Genealogy/wiki/new-NickName)
