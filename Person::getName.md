# $person->getName($options)

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This method returns the name of the Person with various options.  This extends [Record::getName](https://github.com/jcobban/Genealogy/wiki/Record::getName).  Formerly this information was kept in the Person record, but that violated good database design models so this method redirects to `$person->getPriName()->getName($options)`.

The following two statements are identical in function:
```php
$person->getName(Person::NAME_INCLUDE_DATES);
$person->getPriName()->getName(Name::NAME_INCLUDE_DATES);
```

Next: [$person->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Person::get)
