# $family->get($fieldname)

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

This gets the current value of the identified field.  It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'husbsurname'     | returns [$family->getHusbPriName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbgivenname'   | returns [$family->getHusbPriName()['givenname']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbmarrsurname' | returns [$family->getHusbMarName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)  |
| 'husbbirthsd'     | returns [$family->getHusbPriName()['birthsd']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'wifesurname'     |  returns [$family->getWifePriName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifegivenname'   |  returns [$family->getWifePriName()['givenname']](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifemarrsurname' |  returns [$family->getWifeMarName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)  |
| 'wifebirthsd'     |  returns [$family->getWifePriName()['birthsd']](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'marsd'           | returns [$family->getMarEvent()['eventsd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'mard'            | returns [$family->getMarEvent()['eventd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'marendsd'        | returns [$family->getMarEndEvent()['eventsd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'marendd'         | returns [$family->getMarEndEvent()['eventd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'idlrmar'         | returns [$family->getMarEvent()['idlrevent']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'sealsd'          | returns [$family->getSealEvent()['eventsd']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'seald'           | returns [$family->getSealEvent()['eventd']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'idtrseal'        | returns [$family->getSealEvent()['idlrevent']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent) |
| 'sealnote'        | returns [$family->getSealEvent()['desc']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'ldss'            | returns [$family->getSealEvent()['ldstempleready']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'notes'           | returns [$family->getMarEvent()['desc']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'added'           | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'addedtime'       | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'updated'         | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'updatedtime'     | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'idar'            | returns [$family->getMarEvent()['idar']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |



Next: [$Family->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Family::set)
