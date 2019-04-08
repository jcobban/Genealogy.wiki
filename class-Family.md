# class Family

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Family.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Family  table (Familys).  Each entry in this table contains the description of a Family.

## Fields
This record presents the following fields:

| name              | description       | Notes    |
| ----------------- | ----------------- | -------- |
| 'id'              | id                |   |
| 'idmr'            | idmr              |   |
| 'idirhusb'        | idir of husb      |   |
| 'husborder'       | husb order        |   |
| 'husbprefmar'     | husb pref mar     |   |
| 'husbsurname'     | husb surname      | moved to class Name  |
| 'husbgivenname'   | husb givenname    | moved to class Name  |
| 'husbmarrsurname' | husb marrsurname  | moved to class Name  |
| 'husbbirthsd'     | husb birthsd      | moved to class Name  |
| 'idirwife'        | idir of wife      |   |
| 'wifeorder'       | wife order        |   |
| 'wifeprefmar'     | wife pref mar     |   |
| 'wifesurname'     | wife surname      | moved to class Name  |
| 'wifegivenname'   | wife givenname    | moved to class Name  |
| 'wifemarrsurname' | wife marrsurname  | moved to class Name  |
| 'wifebirthsd'     | wife birthsd      | moved to class Name  |
| 'marriednamerule' | married name rule |   |
| 'idms'            | idms              |   |
| 'marsd'           | mar sd            | see [$family->getMarEvent()]()  |
| 'mard'            | mar d             | moved to married Event |
| 'marendsd'        | marend sd         | moved to marriage ended Event  |
| 'marendd'         | marend d          | moved to marriage ended Event  |
| 'idlrmar'         | idlr mar          | moved to married Event  |
| 'sealsd'          | seal sd           | moved to LDS Sealed to Spouse Event  |
| 'seald'           | seal d            | moved to LDS Sealed to Spouse Event  |
| 'idtrseal'        | idtr seal         | moved to LDS Sealed to Spouse Event |
| 'sealnote'        | seal note         | moved to LDS Sealed to Spouse Event  |
| 'ldss'            | ldss              | moved to LDS Sealed to Spouse Event  |
| 'notmarried'      | not married       |   |
| 'nochildren'      | no children       |   |
| 'notes'           | notes             | moved to married Event |
| 'added'           | added             |   |
| 'addedtime'       | added time        |   |
| 'updated'         | updated           |   |
| 'updatedtime'     | updated time      |   |
| 'idar'            | idar              | moved to married Event |
| 'private'         | private           |   |


## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |
| Family::MS_COMMON         | common                |  1 |
| Family::MS_ANNULLED       | annulled              |  2 |
| Family::MS_COMMON_LAW     | common_law            |  3 |
| Family::MS_DIVORCED       | divorced              |  4 |
| Family::MS_MARRIED        | married               |  5 |
| Family::MS_OTHER          | other                 |  6 |
| Family::MS_SEPARATED      | separated             |  7 |
| Family::MS_UNMARRIED      | unmarried             |  8 |
| Family::MS_DIVORCE        | divorce               |  9 |
| Family::MS_SEPARATION     | separation            | 10 |
| Family::MS_PRIVATE        | private               | 11 |
| Family::MS_PARTNERS       | partners              | 12 |
| Family::MS_DEATH_1_SPOUSE | death of 1 spouse     | 13 |
| Family::MS_SINGLE         | single                | 14 |
| Family::MS_FRIENDS        | friends               | 15 |


### Table of Contents
* [new Family($parms)](https://github.com/jcobban/Genealogy/wiki/new-Family)
* [$family->getName()](https://github.com/jcobban/Genealogy/wiki/Family::getName)
* [$family->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Family::get)
* [$family->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Family::set)
* [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::delete)
* [$family->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)

Next: [new Family($parms)](https://github.com/jcobban/Genealogy/wiki/new-Family)
