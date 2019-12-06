# class CountryName

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Country Name table (CountryNames).  Each entry in this table contains the description of the name of a Country in a specific language.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'code3166_1'   | [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code   | 'cc'     |
| 'code639_1'    | [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code  | 'lang'   |
| 'name'         | name          |          |
| 'article'      | article       | 'the'    |
| 'possessive'   | possessive    | 'of'     |

### Table of Contents
* [new CountryName($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountryName)
* [$countryName->getName()](https://github.com/jcobban/Genealogy/wiki/CountryName::getName)
* [$countryName->getCountry()](https://github.com/jcobban/Genealogy/wiki/CountryName::getCountry)
* [$countryName->getLanguage()](https://github.com/jcobban/Genealogy/wiki/CountryName::getLanguage)
* [$countryName->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/CountryName::get)
* [$countryName->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/CountryName::set)
* [$countryName->delete($xml)](https://github.com/jcobban/Genealogy/wiki/CountryName::save)

Next: [new CountryName($parms)](https://github.com/jcobban/Genealogy/wiki/new-CountryName)
