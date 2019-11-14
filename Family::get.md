# $family->get($fieldname)

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

This gets the current value of the identified field.    It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the derived class to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the derived class.  The field name may also be a temporary field defined by assigning a value to it in the [set method](https://github.com/jcobban/Genealogy/wiki/Record::set). This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |

It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'name'            | returns [`$this->getName(array('includedate' => true))`](https://github.com/jcobban/Genealogy/wiki/Family::getName) |
| 'mardate'         | returns `new LegacyDate($family->getMarEvent()['eventd'])->toString()` |
| 'marloc'          | returns `new Location(array('idlr' => $family->getMarEvent()['idlrevent']))->getName()` |
| 'husbsurname'     | returns [`$family->getHusbPriName()['surname']`](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbgivenname'   | returns [`$family->getHusbPriName()['givenname']`](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'husbmarrsurname' | returns [`$family->getHusbMarName()['surname']`](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)  |
| 'husbbirthsd'     | returns [`$family->getHusband()['birthsd']`](https://github.com/jcobban/Genealogy/wiki/Family::getHusbPriName)  |
| 'wifesurname'     |  returns [`$family->getWifePriName()['surname']`](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifegivenname'   |  returns [`$family->getWifePriName()['givenname']`](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'wifemarrsurname' |  returns [`$family->getWifeMarName()['surname']`](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)  |
| 'wifebirthsd'     |  returns [`$family->getWife()['birthsd']`](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)  |
| 'marsd'           | returns [`$family->getMarEvent()['eventsd']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'mard'            | returns [`$family->getMarEvent()['eventd']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'idlrmar'         | returns [`$family->getMarEvent()['idlrevent']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'idarmar'         | returns [`$family->getMarEvent()['idlrevent']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'marendsd'        | returns [`$family->getMarEndEvent()['eventsd']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'marendd'         | returns [`$family->getMarEndEvent()['eventd']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEndEvent)  |
| 'idlrmar'         | returns [`$family->getMarEvent()['idlrevent']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent)  |
| 'sealsd'          | returns [`$family->getSealEvent()['eventsd']`](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'seald'           | returns [`$family->getSealEvent()['eventd']`](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'idtrseal'        | returns [`$family->getSealEvent()['idlrevent']`](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent) |
| 'sealnote'        | returns [`$family->getSealEvent()['desc']`](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'ldss'            | returns [`$family->getSealEvent()['ldstempleready']`](https://github.com/jcobban/Genealogy/wiki/Family::getSealEvent)  |
| 'notes'           | returns [`$family->getMarEvent()['desc']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |
| 'idar'            | returns [`$family->getMarEvent()['idar']`](https://github.com/jcobban/Genealogy/wiki/Family::getMarEvent) |



Next: [$Family->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Family::set)
