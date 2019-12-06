# $countryName->getName()

Up: [class CountryName](https://github.com/jcobban/Genealogy/wiki/class-CountryName)

This method returns the name of the country from the current record.  This overrides the base implementation so that if there was no matching record in the database, `$countryName->isExisting()` returns false, the method returns the primary, English, name of the country from the associated [Country](https://github.com/jcobban/Genealogy/wiki/class-Country) record.  This method is usually called indirectly by calling [$country->getName($lang)](https://github.com/jcobban/Genealogy/wiki/Country::getName).

Next: [$countryName->getCountry()](https://github.com/jcobban/Genealogy/wiki/CountryName::getCountry)
