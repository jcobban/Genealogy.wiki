# class Marriage

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Marriage.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implementthe logical interface to a record in the Marriage Transcriptons table (Marriage) and the Marriage Participants table (MarrigeIndi).  Each entry in this table contains the transcription of a Marriage registration entry, Marriage certficate, Banns certificate, or Marriage LIcense.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'idcr'         | key of record | |


## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |

### Table of Contents
* [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
* [$marriage->getName()](https://github.com/jcobban/Genealogy/wiki/Marriage::getName)
* [$marriage->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Marriage::get)
* [$marriage->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Marriage::set)
* [$marriage->save($xml)](https://github.com/jcobban/Genealogy/wiki/Marriage::delete)
* [$marriage->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Marriage::save)

Next: [new Marriage($parms)](https://github.com/jcobban/Genealogy/wiki/new-Marriage)
