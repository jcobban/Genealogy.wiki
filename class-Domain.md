# class Domain

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Domain.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Domain  table (Domains).  Each entry in this table contains the description of an administrative domain for vital statistics records.

## Fields
This record presents the following fields:

| name             | description   | synonyms |
| ---------------- | ------------- | -------- |
| `'domain'`       | domain identifier string as specified by [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) with the hyphen omitted.  | 'code' |
| `'countrycode'`  | the first two characters in the domain identifier which is the [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) code.  | 'cc' |
| `'state'`        | the remaining characters after the country code, excluding the hyphen separator, which should be a unique code within the country code identifying a component state of a federal nation. | 'statecode', 'prov', 'province' |
| `'language'`     | language code as defined by [BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) | 'lang' |
| `'name'`         | name of the Domain in the specified language|  |
| `'resourcesurl'` | resources URL | |
| `'partof'`       | If this is a first level domain under the country then this is `null`.  Otherwise it contains the ISO 3166-2 domain code of the higher level domain that it is part of.  For example 'GB-BKM' is part of 'GB-ENG'. |
| `'category'`     | The English term for the type of Domain, for example "province", "state", or "territory". A special value is 'Synonym' which indicates that this is not a real domain record, but rather that the `'name'` field contains the actual code (excluding the country code and hyphen) of the record.|


### Table of Contents
* [new Domain($parms)](https://github.com/jcobban/Genealogy/wiki/new-Domain)
* [$domain->getName($options)](https://github.com/jcobban/Genealogy/wiki/Domain::getName)
* [$domain->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Domain::get)
* [$domain->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Domain::set)
* [$domain->getCountry()](https://github.com/jcobban/Genealogy/wiki/Domain::getCountry)

Next: [new Domain($parms)](https://github.com/jcobban/Genealogy/wiki/new-Domain)
