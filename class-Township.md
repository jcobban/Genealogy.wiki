Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Township.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Township  table (Townships).  Each entry in this table contains the description of a Township.

## Fields
This record presents the following fields:

| Township           | description                    | synonyms |
| ------------------ | ------------------------------ | -------- |
| 'domain'           | domain identifier              |    |
| 'county'           | county identifier              |    |
| 'code'             | code, usually the same as name |    |
| 'name'             | name for external display      |    |
| 'within'           | If this registration place is in a township, then the `code` of the township. 
                       If this registration place is a city, then 'City'.  
                       If this registration place is a township, then an empty string.     |    |
| 'location'         | unique numeric key of instance of [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location) | 'idlr' |


### Table of Contents
* [new Township($parms)](https://github.com/jcobban/Genealogy/wiki/new-Township)
* [$township->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Township::set)
* [$township->getName()](https://github.com/jcobban/Genealogy/wiki/Township::getName)

Next: [new Township($parms)](https://github.com/jcobban/Genealogy/wiki/new-Township)