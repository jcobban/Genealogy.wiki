# $family->set($fieldname, $value)

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

This changes the value of the identified field and returns the former value.  It has two parameters: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the derived class to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the derived class.  The field name may also be a temporary field defined by assigning a value to it in this method. This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |
| $value    | The new value to assign to the field. | 

It overloads the base implementation as follows:

| field name     | description |
| -------------- | ----------- |
| 'husbsurname'     | sets [$family->getHusbPriName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbgivenname'   | sets [$family->getHusbPriName()['givenname']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbmarrsurname' | sets [$family->getHusbMarName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)  |
| 'husbbirthsd'     | sets [$family->getHusbPriName()['birthsd']](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'wifesurname'     |  sets [$family->getWifePriName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifegivenname'   |  sets [$family->getWifePriName()['givenname']](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifemarrsurname' |  sets [$family->getWifeMarName()['surname']](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)  |
| 'wifebirthsd'     |  sets [$family->getWifePriName()['birthsd']](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'marsd'           | sets [$family->getMarEvent()['eventsd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'mard'            | sets [$family->getMarEvent()['eventd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'marendsd'        | sets [$family->getMarEndEvent()['eventsd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'marendd'         | sets [$family->getMarEndEvent()['eventd']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'idlrmar'         | sets [$family->getMarEvent()['idlrevent']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'sealsd'          | sets [$family->getSealEvent()['eventsd']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'seald'           | sets [$family->getSealEvent()['eventd']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'idtrseal'        | sets [$family->getSealEvent()['idlrevent']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent) |
| 'sealnote'        | sets [$family->getSealEvent()['desc']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'ldss'            | sets [$family->getSealEvent()['ldstempleready']](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'notes'           | sets [$family->getMarEvent()['desc']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'added'           | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'addedtime'       | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'updated'         | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'updatedtime'     | set by [$family->save($xml)](https://github.com/jcobban/Genealogy/wiki/Family::save)  |
| 'idar'            | sets [$family->getMarEvent()['idar']](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |



Next: [$family->getHusband()](https://github.com/jcobban/Genealogy/wiki/Family::getHusband)
