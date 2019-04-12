# $person->getPriName()

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This method returns the instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) that contains information on the primary name of the Person.  Formerly this information was kept in the Person record, but that violated good database design models.

Example:
```php
$name        = $person->getPriName();
print $name->getName(Name::NAME_INCLUDE_DATES);
print "surname=" . $name->get('surname');
```

Next: [$person->setPriName($fieldPerson)](https://github.com/jcobban/Genealogy/wiki/Person::setPriName)
