
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Family.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Family  table (Families or tblMR).  Each entry in this table contains the description of a Family.

## Fields
This record presents the following fields:

| name              | description       | Notes    |
| ----------------- | ----------------- | -------- |
| 'id'              | id                |   |
| 'idmr'            | idmr              |   |
| 'idirhusb'        | idir of husband      |   |
| 'husborder'       | order of marriage from point of view of husband        |   |
| 'husbprefmar'     | true if this is the husband's preferred marriage     |   |
| 'husbsurname'     | husband surname      | see [$family->getHusbPriName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbgivenname'   | husband given name    | see [$family->getHusbPriName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbmarrsurname' | husband married surname  | see [$family->getHusbMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)  |
| 'husbbirthsd'     | husband internal birthdate for sorting YYYYMMDD     | see [$family->getHusband()](https://github.com/jcobban/Genealogy/wiki/Family::getHusband)  |
| 'idirwife'        | idir of wife      |   |
| 'wifeorder'       | order of marriage from point of view of wife        |   |
| 'wifeprefmar'     | true if this is the wife's preferred marriage     |   |
| 'wifesurname'     | wife surname      | see [$family->getWifePriName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifegivenname'   | wife given name    | see [$family->getWifePriName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifemarrsurname' | wife married surname  | see [$family->getWifeMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)  |
| 'wifebirthsd'     | wife  internal birthdate for sorting YYYYMMD     | see [$family->getWife()](https://github.com/jcobban/Genealogy/wiki/Family::getWife)  |
| 'marriednamerule' | married name rule |   |
| 'idms'            | marriage status code           |   |
| 'marsd'           | internal marriage date for sorting YYYYMMDD         | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'mard'            | marriage date in internal format            | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'marendsd'        | internal marriage end date for sorting YYYYMMDD        | see [$family->getMarEndEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'marendd'         | marriage end date in internal format          | see [$family->getMarEndEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'idlrmar'         | idlr of marriage location          | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'sealsd'          | internal LDS sealing date for sorting YYYYMMD           | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'seald'           | LDS sealing date in internal format            | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'idtrseal'        | idtr of LDS sealing Temple         | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent) |
| 'sealnote'        | LDS sealing note         | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'ldss'            | LDS sealing flag             | see [$family->getSealEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'notmarried'      | never married       |   |
| 'nochildren'      | no children       |   |
| 'notes'           | notes             | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'added'           | added date           |   |
| 'addedtime'       | added time        |   |
| 'updated'         | updated date        |   |
| 'updatedtime'     | updated time      |   |
| 'idar'            | idar of marriage location | see [$family->getMarEvent()](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'private'         | information about this marriage is private           |   |


## Constants
This class defines the following constants which indicate the final status of the Family:

```php
$statusText       = Family::$statusText[$family[idms]];  // English language interpretation
$family['idms']   = Family::MS_ANNULLED;
```

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |
| Family::MS_COMMON         | common               |     1 |
| Family::MS_ANNULLED       | annulled             |     2 |
| Family::MS_COMMON_LAW     | common_law           |     3 |
| Family::MS_DIVORCED       | divorced             |     4 |
| Family::MS_MARRIED        | married              |     5 |
| Family::MS_OTHER          | other                |     6 |
| Family::MS_SEPARATED      | separated            |     7 |
| Family::MS_UNMARRIED      | unmarried            |     8 |
| Family::MS_DIVORCE        | divorce              |     9 |
| Family::MS_SEPARATION     | separation           |    10 |
| Family::MS_PRIVATE        | private              |    11 |
| Family::MS_PARTNERS       | partners             |    12 |
| Family::MS_DEATH_1_SPOUSE | death of 1 spouse    |    13 |
| Family::MS_SINGLE         | single               |    14 |
| Family::MS_FRIENDS        | friends              |    15 |

The class provides two tables for converting values of marriage status obtained from $family['idms'] to text, but they are only in English so application scripts should translate them for Internationalization:
```php
Family::$statusText[$family['idms']]   // value suitable for selection lists
Family::$statusVerb[$family['idms']]   // value suitable for anecdotal text
```

### Table of Contents
* [new Family($parms)](https://github.com/jcobban/Genealogy/wiki/new-Family)
* [$family->getName($options)](https://github.com/jcobban/Genealogy/wiki/Family::getName)
* [$family->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Family::get)
* [$family->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Family::set)
* [$family->getHusband()](https://github.com/jcobban/Genealogy/wiki/Family::getHusband)
* [$family->getHusbPriName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)
* [$family->getHusbMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)
* [$family->getHusbName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbName)
* [$family->getWife()](https://github.com/jcobban/Genealogy/wiki/Family::getWife)
* [$family->getWifePriName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)
* [$family->getWifeMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)
* [$family->getWifeName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifeName)
* [$family->setName($person)](https://github.com/jcobban/Genealogy/wiki/Family::setName)
* [$family->getMarEvent($create)](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)
* [$family->getSealEvent($create)](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)
* [$family->getMarEndEvent($create)](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)
* [$family->getEvents()](https://github.com/jcobban/Genealogy/wiki/Family::getEvents)
* [$family->addEvent($event)](https://github.com/jcobban/Genealogy/wiki/Family::addEvent)
* [$family->getStatus()](https://github.com/jcobban/Genealogy/wiki/Family::getStatus)
* [$family->getStatusVerb()](https://github.com/jcobban/Genealogy/wiki/Family::getStatusVerb)
* [$family->getChildren()](https://github.com/jcobban/Genealogy/wiki/Family::getChildren)
* [$family->addChild($idir)](https://github.com/jcobban/Genealogy/wiki/Family::addChild)
* [$family->detachChild($idcr, $xml)](https://github.com/jcobban/Genealogy/wiki/Family::detachChild)
* [$family->showCitationsXml($top, $citType, $print	= true)](https://github.com/jcobban/Genealogy/wiki/Family::showCitationsXml)
* [$family->showCitationsJson($citType, $print	= true)](https://github.com/jcobban/Genealogy/wiki/Family::showCitationsJson)
* [$family->merge($oldFamily)](https://github.com/jcobban/Genealogy/wiki/Family::merge)
* [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)
* [$family->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Family::delete)

Next: [new Family($parms)](https://github.com/jcobban/Genealogy/wiki/new-Family)
