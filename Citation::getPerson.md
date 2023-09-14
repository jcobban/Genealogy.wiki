# Citation::getPerson

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This method gets the instance of [class Person](https://github.com/jcobban/Genealogy/wiki/class-Record) that is associated with the fact or event documented by this Citation.  If the fact or event is described by an instance of Person, then this method returns the same instance as [$citation->getRecord()](https://github.com/jcobban/Genealogy/wiki/Citation::getRecord).  If the fact is in an instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) then this method returns the Person whose Name it is. If the fact is in an instance of [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child), which documents the relationship between a child and its parents, then this method returns the Person record for the child. If the fact is in an instance of [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family) then this method returns the Person record for the male partner in the Family if there is one, otherwise for the female partner. If the fact is in an instance of [class ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo) then this method returns the Person for whom the indicated research work is to be performed.

```php
    $person          = $citation->getPerson();
```

Next: [$citation->getSource](https://github.com/jcobban/Genealogy/wiki/Citation::getSource)