# $person->getPriName()

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This factory method returns an instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) that contains information on the primary name of the Person.  Formerly this information was kept in the `Person` record, but that violated 3rd Normal Form (3NF).

Example:
```php
$name        = $person->getPriName();
print $name->getName(Name::NAME_INCLUDE_DATES);
print "surname=" . $name->get('surname');
```

Next: [$person->setPriName($fieldPerson)](https://github.com/jcobban/Genealogy/wiki/Person::setPriName)
