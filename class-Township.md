Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Township.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Township  table (Townships).  Each entry in this table contains the description of a Township.

## Fields
This record presents the following fields:

| Township           | description   | synonyms |
| ------------------ | ------------- | -------- |
| 'domain'           | domain identifier       |    |
| 'county'           | county identifier        |    |
| 'code'             | code, usually the same as name          |    |
| 'name'             | name for external display         |    |



### Table of Contents
* [new Township($parms)](https://github.com/jcobban/Genealogy/wiki/new-Township)
* [$township->getName()](https://github.com/jcobban/Genealogy/wiki/Township::getName)
* [$township->get($fieldTownship)](https://github.com/jcobban/Genealogy/wiki/Township::get)
* [$township->set($fieldTownship, $value)](https://github.com/jcobban/Genealogy/wiki/Township::set)
* [$township->save($xml)](https://github.com/jcobban/Genealogy/wiki/Township::delete)
* [$township->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Township::save)

Next: [new Township($parms)](https://github.com/jcobban/Genealogy/wiki/new-Township)