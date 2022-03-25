# $location->getIdlr()

Up: [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location)

This method returns the value of the unique internal record number of the `Location` record within the `Locations` table.  This method returns zero if the record does not have an assigned primary key value yet, that is the record has not yet been inserted into the database and consequently the unique identifier has not yet been assigned by the SQL server. This method is used by [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) to populate the field identifying where the Event took place. 

This method parallels [$address->getIdar()](https://github.com/jcobban/Genealogy/wiki/Address::getIdar) and [$temple->getIdtr()](https://github.com/jcobban/Genealogy/wiki/Temple::getIdtr).

Next: [$location->getName($options)](https://github.com/jcobban/Genealogy/wiki/Location::getName)
