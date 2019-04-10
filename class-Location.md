
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Location.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Location  table (Locations or tblLR).  Each entry in this table contains the description of a Location which may appear in Events.

## Fields
This record presents the following fields:

| name              | description       | synonyms |
| ----------------- | ----------------- | -------- |
| 'idlr'            | idlr              |   |
| 'fsplaceid'       | fsplaceid         |   |
| 'location'        | location          | 'name'  |
| 'used'            | used              |   |
| 'sortedlocation'  | sortedlocation    |   |
| 'latitude'        | latitude          |   |
| 'longitude'       | longitude         |   |
| 'shortname'       | shortname         |   |
| 'preposition'     | preposition       |   |
| 'notes'           | notes             |   |
| 'zoom'            | zoom              |   |
| 'boundary'        | boundary          |   |
| 'county'          | county            | constructed from 'location'  |
| 'searchname'      | search name       | constructed from 'location' |


### Table of Contents
* [new Location($parms)](https://github.com/jcobban/Genealogy/wiki/new-Location)
* [$location->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Location::get)
* [$location->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Location::set)

Next: [new Location($parms)](https://github.com/jcobban/Genealogy/wiki/new-Location)
