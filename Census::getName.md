# $census->getName()

Up: [class Census](https://github.com/jcobban/Genealogy/wiki/class-Census)

This method returns the descriptive name of the census from the current record. If there is no matching record in the database this returns `"$yyyy Census of $countryName"` where `$yyyy` and `$countryName` are defined by:
```php
$country       = new Country(array('cc' => substr($censusid, 0, 2));
$countryName   = $country->getName();
$yyyy          = substr($censusid, 2);
```

Next: [$census->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Census::get)
