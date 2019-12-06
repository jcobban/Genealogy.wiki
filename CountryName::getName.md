# $countryName->getName()

Up: [class CountryName](https://github.com/jcobban/Genealogy/wiki/class-CountryName)

This method returns the name of the country from the current record.  This extends [Record::getName](https://github.com/jcobban/Genealogy/wiki/Record::getName) so that if there was no matching record in the database, that is `$countryName->isExisting()` returns false, the method returns the primary, English, name of the country from the associated [Country](https://github.com/jcobban/Genealogy/wiki/class-Country) record.  This method is usually called indirectly by calling [$country->getName($lang)](https://github.com/jcobban/Genealogy/wiki/Country::getName).

Next: [$countryName->getCountry()](https://github.com/jcobban/Genealogy/wiki/CountryName::getCountry)
