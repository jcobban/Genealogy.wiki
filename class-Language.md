
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Language.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Language  table (Languages).  Each entry in this table contains the description of a Language.

## Fields
This record presents the following fields:

| name              | description   | synonyms |
| ----------------- | ------------- | -------- |
| 'code639_1'       | ISO 639-1 two character language code| 'code'  |
| 'name'            | name          |   |
| 'nativename'      | nativename    |   |
| 'article'         | article       | 'the'  |
| 'possessive'      | possessive    | 'of'  |
| 'conjunction'     | conjunction   |   |
| 'dateprefix'      | dateprefix    |   |
| 'sorry'           | sorry         |   |


### Table of Contents
* [new Language($parms)](https://github.com/jcobban/Genealogy/wiki/new-Language)
* [$language->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Language::get)
* [$language->getName()](https://github.com/jcobban/Genealogy/wiki/Language::getName)
* [$language->getNativeName()](https://github.com/jcobban/Genealogy/wiki/Language::getNativeName)
* [$language->getCountry()](https://github.com/jcobban/Genealogy/wiki/Language::getCountry)
* [$language->getSorry()](https://github.com/jcobban/Genealogy/wiki/Language::getSorry)

Next: [new Language($parms)](https://github.com/jcobban/Genealogy/wiki/new-Language)
