# class Country

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Country table (Countries).  Each entry in this table contains the description of a Country.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'code'         | [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code          | 'cc' |
| 'name'         | name          | |
| 'dialingcode'  | [E.164](https://en.wikipedia.org/wiki/List_of_country_calling_codes) international dialing code | |
| 'currency'     | [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217) currency code | |

These records are maintained by [Country Table Update](https://github.com/jcobban/Genealogy/wiki/TopLevel-CountriesEdit.php).

### Table of Contents
* [new Country($parms)](https://github.com/jcobban/Genealogy/wiki/new-Country)
* [$country->getName($language)](https://github.com/jcobban/Genealogy/wiki/Country::getName)


Next: [new Country($parms)](https://github.com/jcobban/Genealogy/wiki/new-Country)

