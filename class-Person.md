Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Person.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Person  table (Persons or tblIR).  Each entry in this table contains the description of a Person in the family tree.

## Fields
This record presents the following fields:

| Person             | description   | 
| ------------------ | ------------- |
| 'id'               | internal auto-increment sequence |   
| 'idir'             | external unique numeric identifier |   
| 'fsid'             | [FamilySearch](https://www.familysearch.org/) identifier  |   
| 'gender'           | gender.  0 for male, 1 for female, 3 for cis, trans, or unknown       |   
| 'living'           | 1 if known to still be alive  |   
| 'idmrpref'         | numeric key of instance of [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family) for preferred marriage     |   
| 'idmrparents'      | numeric key of instance of [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family) for preferred parents  |   
| 'idar'             | numeric key of instance of [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address) |   
| 'ancinterest'      | ancestor interest string |   
| 'decinterest'      | descendant interest string |   
| 'ancestralref'     | ancestral reference string |   
| 'notes'            | extended text of general notes.  This may contain HTML.        |   
| 'references'       | extended text of references.  This may contain HTML.   |   
| 'medical'          | extended text of medical notes.  This may contain HTML.     |   
| 'added'            | the date this record was added        |   
| 'addedtime'        | the time this record was added    |   
| 'updated'          | the date this record was last updated     |   
| 'updatedtime'      | the time this records was last updated  |   
| 'nevermarried'     | 1 if never married |   
| 'intellishare'     | intellishare |   
| 'private'          | 1 if private      |   
| 'dna'              | dna          |   
| 'fssync'           | [FamilySearch](https://www.familysearch.org/) synchronization       |   
| 'fsdups'           | [FamilySearch](https://www.familysearch.org/) duplicates       |   
| 'fsordinance'      | [FamilySearch](https://www.familysearch.org/) ordinance  |   
| 'fslinks'          | [FamilySearch](https://www.familysearch.org/) links      |   

## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant                      | description           | value |
| ----------------------------- | --------------------- | ----- |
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
* [$person->getName($options)](https://github.com/jcobban/Genealogy/wiki/Person::getName)
* [$person->getFamilies()](https://github.com/jcobban/Genealogy/wiki/Person::getFamilies)
* [$person->getParents()](https://github.com/jcobban/Genealogy/wiki/Person::getParents)
* [$person->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Person::get)
* [$person->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Person::set)
* [$person->getBirthEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getBirthEvent)
* [$person->getChristeningEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getChristeningEvent)
* [$person->getBaptismEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getBaptismEvent)
* [$person->getConfirmationEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getConfirmationEvent)
* [$person->getInitiatoryEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getInitiatoryEvent)
* [$person->getEndowEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getEndowEvent)
* [$person->getDeathEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getDeathEvent)
* [$person->getBuriedEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getBuriedEvent)
* [$person->getEvents()](https://github.com/jcobban/Genealogy/wiki/Person::getEvents)
* [$person->addEvent($parms)](https://github.com/jcobban/Genealogy/wiki/Person::addEvent)
* [$person->mergeFrom($indiv2)](https://github.com/jcobban/Genealogy/wiki/Person::mergeFrom)
* [$person->getBPrivLim()](https://github.com/jcobban/Genealogy/wiki/Person::getBPrivLim)
* [$person->getDPrivLim()](https://github.com/jcobban/Genealogy/wiki/Person::getDPrivLim)
* [$person->toXml($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/Person::toXml)
* [$person->toJson($print, $options)](https://github.com/jcobban/Genealogy/wiki/Person::toJson)
* [$person->save($xml)](https://github.com/jcobban/Genealogy/wiki/Person::save)
* [$person->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Person::delete)

Next: [new Person($parms)](https://github.com/jcobban/Genealogy/wiki/new-Person)
