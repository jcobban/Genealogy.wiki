# class Concession
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Concessionss table (Concessions).  Each entry in this table contains the description of a Concession.

## Fields
This record presents the following fields:

| name           | description                 | synonyms |
| -------------- | --------------------------- | -------- |
| 'domain'	 | Domain ID, see [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain) |  |
| 'county'	 | county ID, see [class County](https://github.com/jcobban/Genealogy/wiki/class-County) |  |
| 'township'	 | township name               |  |
| 'conid'	 | concession identifier       |  |
| 'order'	 | order within township       | 'conorder' |
| 'firstlot'	 | first lot number            |  |
| 'lastlot'	 | last lot number             |  |
| 'latitude'	 | center latitude of lot 1    |  |
| 'longitude'	 | center longitude of lot 1   |  |
| 'latbylot'	 | diff latitude for lot n+1   |  |
| 'longbylot'	 | diff longitude for lot n+1  |  |


### Table of Contents
* [new Concession($parms)](https://github.com/jcobban/Genealogy/wiki/new-Concession)
* [$Concession->getName()](https://github.com/jcobban/Genealogy/wiki/Concession::getName)
* [$Concession->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Concession::get)
* [$Concession->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Concession::set)
* [$Concession->save($xml)](https://github.com/jcobban/Genealogy/wiki/Concession::delete)
* [$Concession->delete($xml)](https://github.com/jcobban/Genealogy/wiki/Concession::save)

Next: [new Concession($parms)](https://github.com/jcobban/Genealogy/wiki/new-Concession)
