# class CountryName

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the CountryName table (CountryNames).  Each entry in this table contains the description of a CountryName.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'code3166_1'   | ISO3166-1 country code   | 'cc'     |
| 'code639_1'    | ISO 639-1 language code  | 'lang'   |
| 'name'         | name          |          |
| 'article'      | article       | 'the'    |
| 'possessive'   | possessive    | 'of'     |

### Table of Contents
* [new CountryName($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountryName)
* [$countryName->getName()](https://github.com/jcobban/Genealogy/wiki/CountryName-getName)
* [$countryName->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/CountryName-get)
* [$countryName->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/CountryName-set)
* [$countryName->save($xml)](https://github.com/jcobban/Genealogy/wiki/CountryName-delete)
* [$countryName->delete($xml)](https://github.com/jcobban/Genealogy/wiki/CountryName-save)

Next: [new CountryName($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountryName)
