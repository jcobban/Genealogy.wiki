# $person->setPriName($name)

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This method changes the instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) that contains information on the primary name of the Person.  Formerly this information was kept in the Person record, but that violated good database design models.  It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $name     | an instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) that contains information on the primary name of the Person. |


Example:
```php
$name          = new Name($parms);
$person->setPriName($name);
```

Next: [$person->getName($options)](https://github.com/jcobban/Genealogy/wiki/Person::getName)
