# class Domain

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Domain.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Domain  table (Domains).  Each entry in this table contains the description of an administrative domain for vital statistics records.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'domain' | domain identifier string | 'code', 'state', 'prov', 'province', 'countrycode', 'cc' |
| 'language' | language code, either 'll' or 'll-CC' | 'lang' |
| 'name' | name of the Domain in the specified language|  |
| 'resourcesurl' | resources URL | |

Fields 'countrycode' and 'cc' reference the first two characters of 'domain'.

Fields 'state', 'prov', and 'province' reference the portion of 'domain' starting after the two character country code.

### Table of Contents
* [new Domain($parms)](https://github.com/jcobban/Genealogy/wiki/new-Domain)
* [$domain->getName($options)](https://github.com/jcobban/Genealogy/wiki/Domain::getName)
* [$domain->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Domain::get)
* [$domain->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Domain::set)
* [$domain->getCountry()](https://github.com/jcobban/Genealogy/wiki/Domain::getCountry)
* [$domain->save($xml)](https://github.com/jcobban/Genealogy/wiki/Domain::delete)
* [$domain->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Domain::save)

Next: [new Domain($parms)](https://github.com/jcobban/Genealogy/wiki/new-Domain)
