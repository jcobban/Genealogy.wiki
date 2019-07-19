Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Person.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Person  table (Persons or tblIR).  Each entry in this table contains the description of a Person in the family tree.

## Fields
This record presents the following fields:

| Person           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'id'               | id           |   |
| 'idir'             | idir         |   |
| 'fsid'             | fsid         |   |
| 'gender'           | gender       |   |
| 'living'           | living       |   |
| 'idmrpref'         | preferred family     |   |
| 'idmrparents'      | preferred parents  |   |
| 'idar'             | idar         |   |
| 'ancinterest'      | ancestor interest  |   |
| 'decinterest'      | decendant interest  |   |
| 'ancestralref'     | ancestral ref |   |
| 'notes'            | notes        |   |
| 'references'       | references   |   |
| 'medical'          | medical      |   |
| 'added'            | added        |   |
| 'addedtime'        | added time    |   |
| 'updated'          | updated      |   |
| 'updatedtime'      | updated time  |   |
| 'nevermarried'     | never married |   |
| 'intellishare'     | intellishare |   |
| 'private'          | private      |   |
| 'dna'              | dna          |   |
| 'fssync'           | famlysearch sync       |   |
| 'fsdups'           | familysearch dups       |   |
| 'fsordinance'      | familysearch ordinance  |   |
| 'fslinks'          | familysearch links      |   |

## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant                  | description          | value |
| ------------------------- | -------------------- | ----- |
| Person::MALE                  | male                  | 0 |
| Person::FEMALE                | female                | 1 |
| Person::UNKNOWN               | unknown               | 2 |
| Person::NAME_INCLUDE_DATES    | name_include_dates    | 1 |
| Person::NAME_SURNAME_FIRST    | name_surname_first    | 2 |
| Person::NAME_INCLUDE_LOCS     | name_include_locs     | 4 |

### Table of Contents
* [new Person($parms)](https://github.com/jcobban/Genealogy/wiki/new-Person)
* [Person::getPerson($idir)](https://github.com/jcobban/Genealogy/wiki/Person::getPerson)
* [$person->getPriName()](https://github.com/jcobban/Genealogy/wiki/Person::getPriName)
* [$person->setPriName($name)](https://github.com/jcobban/Genealogy/wiki/Person::setPriName)
* [$person->getName($options)](https://github.com/jcobban/Genealogy/wiki/Person::getName)
* [$person->get($fieldPerson)](https://github.com/jcobban/Genealogy/wiki/Person::get)
* [$person->set($fieldPerson, $value)](https://github.com/jcobban/Genealogy/wiki/Person::set)
* [$person->toXml($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/Person::toXml)
* [$person->toJson($print, $options)](https://github.com/jcobban/Genealogy/wiki/Person::toJson)
* [$person->save($xml)](https://github.com/jcobban/Genealogy/wiki/Person::delete)
* [$person->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Person::save)

Next: [new Person($parms)](https://github.com/jcobban/Genealogy/wiki/new-Person)
