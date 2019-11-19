
Up: [Family Tree Implementation](https://github.com/jcobban/Genealogy/wiki/Family-Tree-Implementation)

This script is invoked from JavaScript, in particular the Location services function `locationChanged` to search the database for instances of [`class Location`](https://github.com/jcobban/Genealogy/wiki/class-Location) that match a request.  It returns a JavaScript Object Notation (JSON) document containing the content of the matching objects.

This script is invoked with parameters which are use to restrict the response.  If no parameters are specified it returns the first 40 entries in the table of Locations.
Parameters (passed by method='GET'):

| parameter     | description |
| ------------- | ----------- |
| 'limit'       | specify the maximum number of records to return, default 40 |
| 'name'        | specifies to search for Locations whose location name starts with the specified string or whose short name is an exact match. |
| 'idlr'        | identifies a specific instance of Location by its internal numeric key |
| 'fsplaceid'   | LDS FamilySearch place id |
| 'location'    | location name pattern.  This is a regular expression.  For example a simple string matches all Locations whose name **contains** the specified string.  |
| 'sortedlocation' | pattern match to the sort key used when displaying a list of locations |
| 'latitude'    | latitude |
| 'longitude'   | longitude |
| 'shortname'   | pattern match to the short name |
| 'preposition' | preposition used before the location.  The empty string displays "at". |
| 'notes'       | pattern match to notes |
| 'zoom'        | map zoom level, an integer |
| 'boundary'    | boundary, a comma list of longitude and latitude values |

This information is also available with slightly different parameters and results using [getRecordJson.php](https://github.com/jcobban/Genealogy/wiki/TopLevel-getRecordJson.php).

Next: [FamilyTree getLocationXml.php](https://github.com/jcobban/Genealogy/wiki/FamilyTree-getLocationXml-php)
