# class GraveStone

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/GraveStone.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Grave Stone  table (GraveStones).  Each entry in this table contains the description of an individual from a Grave Stone.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'gs_index'     | gs_index      | 'index'  |
| 'county'       | county        |   |
| 'township'     | township      |   |
| 'cemetery'     | cemetery      |   |
| 'zone'         | zone          |   |
| 'row'          | row           |   |
| 'plot'         | plot          |   |
| 'side'         | side          |   |
| 'surname'      | surname       |   |
| 'givenname'    | givenname     |   |
| 'text'         | text          |   |


### Table of Contents
* [new GraveStone($parms)](https://github.com/jcobban/Genealogy/wiki/new-GraveStone)
* [$stone->getName()](https://github.com/jcobban/Genealogy/wiki/GraveStone::getName)
* [$stone->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/GraveStone::get)
* [$stone->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/GraveStone::set)

Next: [new GraveStone($parms)](https://github.com/jcobban/Genealogy/wiki/new-GraveStone)
