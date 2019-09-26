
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
| 'sortedlocation'  | sortedlocation    | This is the value of 'location' rearranged if necessary so that all of the addresses on a particular street or in a rural concession sort naturally by lot number.  |
| 'latitude'        | latitude          |   |
| 'longitude'       | longitude         |   |
| 'shortname'       | shortname         |   |
| 'preposition'     | preposition       |   |
| 'notes'           | notes             |   |
| 'zoom'            | zoom              | This is set based upon how narrow the location is, that is how many comma-separated parts there are to the location.  |
| 'boundary'        | boundary          |   |
| 'county'          | county            | If the value of 'location' is of a form "..., $name, SS, CC" where `new County(array('domain' => "CCSS", 'name' => $name)->isExisting()` is true then field 'county' is set to $name. |
| 'searchname'      | search name       | constructed from 'location' to create a value which optimizes the Google geolocation algorithm. In particular Google does not interpret rural property descriptions and only includes county names as part of the search if they are explicitly identified as county names by the insertion of " county" after the county name. |

The following are examples of how the fields 'searchname', and 'county' are constructed.

| location          | search name       | county   |
| ----------------- | ----------------- | -------- |
| Lansdowne, Leeds & Grenville, ON, CA | Lansdowne, Leeds & Grenville county, ON, CA | Leeds & Grenville | lot 7 1RN, Mosa, Middlesex, ON, CA | Mosa, Middlesex county, ON, CA | Middlesex |
| Delaware, Middlesex, ON, CA | Delaware, Middlesex county, ON, CA | Middlesex |
| Middlemiss, Ekfrid, Middlesex, ON, CA | Middlemiss, Ekfrid, Middlesex county, ON, CA | Middlesex |
| N ½ lot 10 1RN, Ekfrid, Middlesex, ON, CA | Ekfrid, Middlesex county, ON, CA | Middlesex |


The following are examples of how the field 'sortedlocation' is constructed in order to display locations in the intuitive order by lot number.

| location          | sorted location       | 
| ----------------- | ----------------- |
| N ½ lot 7 1RN, Ekfrid, Middlesex, ON, CA | 1Rn, Ekfrid, Middlesex, ON, CA, lot 07N ½  |
| lot 8 1RN, Ekfrid, Middlesex, ON, CA | 1RN, Ekfrid, Middlesex, ON, CA, lot 08 |
| N ½ lot 10 1RN, Ekfrid, Middlesex, ON, CA | R1n, Ekfrid, Middlesex, ON, CA, lot 10N ½  |
| 39 King St, London, ON, CA | King St, London, ON, CA, 039 |
| 224 King St, London, ON, CA | King St, London, ON, CA, 224 |

### Table of Contents
* [new Location($parms)](https://github.com/jcobban/Genealogy/wiki/new-Location)
* [$location->getName()](https://github.com/jcobban/Genealogy/wiki/Location::getName)
* [$location->getNotes()](https://github.com/jcobban/Genealogy/wiki/Location::getNotes)
* [$location->getLatitude()](https://github.com/jcobban/Genealogy/wiki/Location::getLatitude)
* [$location->getLongitude()](https://github.com/jcobban/Genealogy/wiki/Location::getLongitude)
* [$location->getZoom()](https://github.com/jcobban/Genealogy/wiki/Location::getZoom)
* [$location->getPreposition()](https://github.com/jcobban/Genealogy/wiki/Location::getPreposition)
* [$location->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Location::get)
* [$location->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Location::set)

Next: [new Location($parms)](https://github.com/jcobban/Genealogy/wiki/new-Location)
