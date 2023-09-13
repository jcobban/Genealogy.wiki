# Citation::getCitTypeText

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This method returns a character string identifying the type of record that the `idime` value refers to:

```php
    $rectype           = $citation->getCitTypeText();
```

The return value is one of the following:

| return value | meaning |
| ------------ | ------- |
| 'IDIR'       | `idime` identifies  an instance of [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person) |
| 'IDCR'       | `idime` identifies an instance of [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child) |
| 'IDNX'       | `idime` identifies an instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) |
| 'IDMR'       | `idime` identifies an instance of [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family) |
| 'IDER'       | `idime` identifies an instance of [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) |
| 'IDTD'       | `idime` identifies an instance of [class ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo) |

Next: [$citation->getDetail()](https://github.com/jcobban/Genealogy/wiki/Citation::getDetail)