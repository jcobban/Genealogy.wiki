# class Family

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Family.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Family  table (Familys).  Each entry in this table contains the description of a Family.

## Fields
This record presents the following fields:

| name              | description       | synonyms |
| ----------------- | ----------------- | -------- |
| 'id'              | id                |   |
| 'idmr'            | idmr              |   |
| 'idirhusb'        | idir of husb      |   |
| 'husborder'       | husb order        |   |
| 'husbprefmar'     | husb pref mar     |   |
| 'husbsurname'     | husb surname      |   |
| 'husbgivenname'   | husb givenname    |   |
| 'husbmarrsurname' | husb marrsurname  |   |
| 'husbbirthsd'     | husb birthsd      |   |
| 'idirwife'        | idir of wife      |   |
| 'wifeorder'       | wife order        |   |
| 'wifeprefmar'     | wife pref mar     |   |
| 'wifesurname'     | wife surname      |   |
| 'wifegivenname'   | wife givenname    |   |
| 'wifemarrsurname' | wife marrsurname  |   |
| 'wifebirthsd'     | wife birthsd      |   |
| 'marriednamerule' | married name rule |   |
| 'idms'            | idms              |   |
| 'marsd'           | mar sd            |   |
| 'mard'            | mar d             |   |
| 'marendsd'        | marend sd         |   |
| 'marendd'         | marend d          |   |
| 'idlrmar'         | idlr mar          |   |
| 'sealsd'          | seal sd           |   |
| 'seald'           | seal d            |   |
| 'idtrseal'        | idtr seal         |   |
| 'sealnote'        | seal note         |   |
| 'ldss'            | ldss              |   |
| 'templetag'       | temple tag        |   |
| 'tag1'            | tag1              |   |
| 'tag2'            | tag2              |   |
| 'tag3'            | tag3              |   |
| 'tag4'            | tag4              |   |
| 'tag5'            | tag5              |   |
| 'tag6'            | tag6              |   |
| 'tag7'            | tag7              |   |
| 'tag8'            | tag8              |   |
| 'tag9'            | tag9              |   |
| 'taggroup'        | tag group         |   |
| 'srchtag'         | srch tag          |   |
| 'qstag'           | qstag             |   |
| 'remindertag'     | reminder tag      |   |
| 'notmarried'      | not married       |   |
| 'nochildren'      | no children       |   |
| 'alreadyused'     | already used      |   |
| 'ltmp1'           | ltmp1             |   |
| 'ltmp2'           | ltmp2             |   |
| 'notes'           | notes             |   |
| 'ppcheck'         | ppcheck           |   |
| 'added'           | added             |   |
| 'addedtime'       | added time        |   |
| 'updated'         | updated           |   |
| 'updatedtime'     | updated time      |   |
| 'idar'            | idar              |   |
| 'hphrase'         | hphrase           |   |
| 'wphrase'         | wphrase           |   |
| 'rphrase'         | rphrase           |   |
| 'rphrase2'        | rphrase2          |   |
| 'userref'         | userref           |   |
| 'mphrase'         | mphrase           |   |
| 'sphrase'         | sphrase           |   |
| 'husbwifeover1'   | husb wife over1   |   |
| 'wifehusbover1'   | wife husb over1   |   |
| 'husbwifeover2'   | husb wife over2   |   |
| 'wifehusbover2'   | wife husbover2    |   |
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
