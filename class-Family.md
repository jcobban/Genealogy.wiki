
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Family.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Family  table (Families or tblMR).  Each entry in this table contains the description of a Family.

## Fields
This record presents the following fields:

| name              | description       | Notes    |
| ----------------- | ----------------- | -------- |
| 'id'              | id                |   |
| 'idmr'            | idmr              |   |
| 'idirhusb'        | idir of husb      |   |
| 'husborder'       | husb order        |   |
| 'husbprefmar'     | husb preferred mar     |   |
| 'husbsurname'     | husb surname      | see [$family->getHusbPriName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbgivenname'   | husb givenname    | see [$family->getHusbPriName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbmarrsurname' | husb marrsurname  | see [$family->getHusbMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)  |
| 'husbbirthsd'     | husb birthsd      | see [$family->getHusband()](https://github.com/jcobban/Genealogy/wiki/Family::getHusband)  |
| 'idirwife'        | idir of wife      |   |
| 'wifeorder'       | wife order        |   |
| 'wifeprefmar'     | wife preferred mar     |   |
| 'wifesurname'     | wife surname      | see [$family->getWifePriName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifegivenname'   | wife givenname    | see [$family->getWifePriName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifemarrsurname' | wife marrsurname  | see [$family->getWifeMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)  |
| 'wifebirthsd'     | wife birthsd      | see [$family->getWife()](https://github.com/jcobban/Genealogy/wiki/Family::getWife)  |
| 'marriednamerule' | married name rule |   |
| 'idms'            | marriage status              |   |
| 'marsd'           | mar sd            | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'mard'            | mar d             | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'marendsd'        | marend sd         | see [$family->getMarEndEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'marendd'         | marend d          | see [$family->getMarEndEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'idlrmar'         | idlr mar          | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'sealsd'          | seal sd           | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'seald'           | seal d            | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'idtrseal'        | idtr seal         | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent) |
| 'sealnote'        | seal note         | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'ldss'            | ldss              | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'notmarried'      | not married       |   |
| 'nochildren'      | no children       |   |
| 'notes'           | notes             | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'added'           | added             |   |
| 'addedtime'       | added time        |   |
| 'updated'         | updated           |   |
| 'updatedtime'     | updated time      |   |
| 'idar'            | idar              | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'private'         | private           |   |


## Constants
This class defines the following constants which indicate the final status of the Family:

```php
$statusText       = Family::$statusText[$family[idms]];  // English language interpretation
$family['idms']   = Family::MS_ANNULLED;
```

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

The class provides two tables for converting values of marriage status obtained from $family['idms'] to text, but they are only in English:
```php
Family::$statusText[$family['idms']]   // value suitable for selection lists
Family::$statusVerb[$family['idms']]   // value suitable for anecdotal text
```
Also the script [/FamilyTree/Person.php](https://www.jamescobban.net/FamilyTree/Person.php?idir=10028&lang=fr) does not currently translate these codes into the requested language.

### Table of Contents
* [new Family($parms)](https://github.com/jcobban/Genealogy/wiki/new-Family)
* [$family->getName()](https://github.com/jcobban/Genealogy/wiki/Family::getName)
* [$family->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Family::get)
* [$family->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Family::set)
* [$family->getHusband()](https://github.com/jcobban/Genealogy/wiki/Family::getHusband)
* [$family->getHusbPriName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)
* [$family->getHusbName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)
* [$family->getHusbMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)
* [$family->getWife()](https://github.com/jcobban/Genealogy/wiki/Family::getWife)
* [$family->getWifePriName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)
* [$family->getWifeName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)
* [$family->getWifeMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)
* [$family->setName()](https://github.com/jcobban/Genealogy/wiki/Family::setName)
* [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)
* [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)
* [$family->getMarEndEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)
* [$family->getEvents()](https://github.com/jcobban/Genealogy/wiki/Family::getEvents)
* [$family->addEvent()](https://github.com/jcobban/Genealogy/wiki/Family::addEvent)
* [$family->getStatus()](https://github.com/jcobban/Genealogy/wiki/Family::getStatus)
* [$family->getStatusVerb()](https://github.com/jcobban/Genealogy/wiki/Family::getStatusVerb)
* [$family->getChildren()](https://github.com/jcobban/Genealogy/wiki/Family::getChildren)
* [$family->addChild()](https://github.com/jcobban/Genealogy/wiki/Family::addChild)
* [$family->detachChild()](https://github.com/jcobban/Genealogy/wiki/Family::detachChild)
* [$family->showCitationsXml()](https://github.com/jcobban/Genealogy/wiki/Family::showCitationsXml)
* [$family->showCitationsJson()](https://github.com/jcobban/Genealogy/wiki/Family::showCitationsJson)
* [$family->merge($oldFamily)](https://github.com/jcobban/Genealogy/wiki/Family::merge)
* [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)
* [$family->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Family::delete)

Next: [new Family($parms)](https://github.com/jcobban/Genealogy/wiki/new-Family)
