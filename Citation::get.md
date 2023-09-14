# $citation->get($fieldname)

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This gets the current value of the identified field.  It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation) to facilitate readability.  The field name may also be a temporary field defined by assigning a value to it by the method [$citation->set](https://github.com/jcobban/Genealogy/wiki/Citation::set). This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |

It overloads the base implementation as described by the [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation) description.

```php
    $value         = $citation->get($field);          // raw access
    $value         = $citation[$field];               // synonym
```

This method returns the current value of the field. This method returns null if the field name does not correspond to any field in the record, and generates a warning message.

There are several methods which exist to access specific fields within the record:

| method          | equivalent to | notes |
|-----------------|---------------|----------|
| [$cit->getIdsx() ](https://github.com/jcobban/Genealogy/wiki/Citation::getIdsx) | $cit->get('idsx') | |
| [$cit->getIdsxr() ](https://github.com/jcobban/Genealogy/wiki/Citation::getIdsr) | $cit->get('idsr') | |
| [$cit->getIdime() ](https://github.com/jcobban/Genealogy/wiki/Citation::getIdime) | $cit->get('idime') | |
| [$cit->getCitType() ](https://github.com/jcobban/Genealogy/wiki/Citation::getCitType) | $cit->get('type') | [$citation->getCitTypeText()](https://github.com/jcobban/Genealogy/wiki/Citation::getCitTypeText) |
| [$cit->getDetail() ](https://github.com/jcobban/Genealogy/wiki/Citation::getDetail) | $cit->get('srcdetail') | returns empty string in place of null |
| [$cit->getPage() ](https://github.com/jcobban/Genealogy/wiki/Citation::getPage) | $cit->get('srcdetail') | returns empty string in place of null |
| [$cit->getDetailText() ](https://github.com/jcobban/Genealogy/wiki/Citation::getDetailText) | $cit->get('srcdettext') | returns empty string in place of null |
| [$cit->getDetailNote() ](https://github.com/jcobban/Genealogy/wiki/Citation::getDetailNote) | $cit->get('srcdetnote') | returns empty string in place of null |
| [$cit->getOrder() ](https://github.com/jcobban/Genealogy/wiki/Citation::getOrder) | $cit->get('order') | returns 0 in place of null |
| [$cit->getSurety() ](https://github.com/jcobban/Genealogy/wiki/Citation::getSurety) | $cit->get('srcsurety') | returns Citation::SURETY_ALMOSTCERTAIN in place of null |






Next: [$cit->getIdsx() ](https://github.com/jcobban/Genealogy/wiki/Citation::getIdsx)