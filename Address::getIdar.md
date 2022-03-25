# $address->getIdar()

Up: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)

This method returns the value of the unique internal record number of the `Address` record within the `Addresses` table.  This method returns zero if the record does not have an assigned primary key value yet, that is the record has not yet been inserted into the database and consequently the unique identifier has not yet been assigned by the SQL server. This method is used by [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) to populate the field identifying where the Event took place. 

This method parallels [$location->getIdlr()](https://github.com/jcobban/Genealogy/wiki/Location::getIdlr) and [$temple->getIdtr()](https://github.com/jcobban/Genealogy/wiki/Temple::getIdtr).

Next: [$address->getName($options)](https://github.com/jcobban/Genealogy/wiki/Address::getName)
