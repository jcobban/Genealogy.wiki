Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/ToDo.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the ToDo  table (tblTD).  Each entry in this table contains the description of a pending work item.

## Fields
This record presents the following fields:

| field name        | description            | synonyms |
| ----------------- | ---------------------- | -------- |
| 'idtd'            | unique numeric key     |    |
| 'todotype'        | to do type             | 'type'   |
| 'idir'            | idir                   |    |
| 'idtc'            | to do document category | 'category'   |
| 'idtl'            | identifier of instance of [class `Locatio`n](https://github.com/jcobban/Genealogy/wiki/class-Location)|    |
| 'todoname'        | to do name             | 'name'  |
| 'username'        | name of the instance of [class `User`](https://github.com/jcobban/Genealogy/wiki/class-User) that created this work item |    |
| 'openedsd'        | opened sorting date (yyyymmdd) |    |
| 'openedd'         | opened internal date   |    |
| 'remindersd'      | reminder sorting date  |    |
| 'reminderd'       | reminder internal date |    |
| 'closedd'         | closed text date       |    |
| 'idar'            | identifier of instance of [Address](https://github.com/jcobban/Genealogy/wiki/class-Address)  |    |
| 'status'          | status                 |    |
| 'priority'        | priority               |    |
| 'desc'            | desc                   | 'notes'  |
| 'results'         | results                |    |
| 'filingref'       | filingref              |    |

Note that this implementation does not use the `ToDoLocations` table (tblTL).

## Constants
This class defines the following constants which indicate the type of source document which the work item focuses on:

| constant                  | description           | value |
| ------------------------- | --------------------- | ----- |
| TC_NULL                   | null                  |  1 |
| TC_BIRTH_CERTIFICATE      | birth certificate     |  2 |
| TC_CEMETERY               | cemetery              |  3 |
| TC_CENSUS                 | census                |  4 |
| TC_CHURCH_RECORD          | church record         |  5 |
| TC_COURT_RECORD           | court record          |  6 |
| TC_DEATH_CERTIFICATE      | death certificate     |  7 |
| TC_IMMIGRATION            | immigration record    |  8 |
| TC_LAND_DEED              | land deed             |  9 |
| TC_LAND_PATENT            | land patent           | 10 |
| TC_MARRIAGE_CERTIFICATE   | marriage certificate  | 11 |
| TC_MILITARY_RECORD        | military record       | 12 |
| TC_NATURALIZATION         | naturalization        | 13 |
| TC_OBITUARY               | obituary              | 14 |
| TC_PROBATE_ESTATE         | probate estate        | 15 |
| TC_SHIP_PASSENGER_LIST    | ship passenger list   | 16 |
| TC_SS_DEATH_INDEX         | US Social Security Death Index | 17 |
| TC_TAX_RECORDS            | tax records           | 18 |
| TC_TOMBSTONE              | tombstone             | 19 |
| TC_WILL                   | will                  | 20 |


### Table of Contents
* [new ToDo($parms)](https://github.com/jcobban/Genealogy/wiki/new-ToDo)
* [$todo->getName()](https://github.com/jcobban/Genealogy/wiki/ToDo::getName)
* [$todo->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/ToDo::set)

Next: [new ToDo($parms)](https://github.com/jcobban/Genealogy/wiki/new-ToDo)
