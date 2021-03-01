Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This static array contains a translation from the value of the `'type'` field to the type of `Record` containing the details of the fact or Event which is documented by this `Citation`. Each element in this array contains a string:

| value  | Record Class |
| ------ | ------------ |
| 'IDCR' | [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child)  |
| 'IDER' | [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event)  |
| 'IDIR' | [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person) |
| 'IDMR' | [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family) |
| 'IDNX' | [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name)   |
| 'IDTD' | [class ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo)   |

```php
    $recType           = Citation::$recType;
    if (array_key_exists($type, $recType))
        $keyname       = $recType[$type];
    else
        $keyname       = null;
```
This is seldom used because in most cases the application wants access to the actual record, which is obtained using [$citation->getRecord()](https://github.com/jcobban/Genealogy/wiki/Citation::getRecord)

Next: [class CitationSet](https://github.com/jcobban/Genealogy/wiki/class-CitationSet)