# $location->get($fieldname)

Up: [class CensusLine](https://github.com/jcobban/Genealogy/wiki/class-Location)

The method get takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $fieldname | string that identifies the field whose value is to be returned. |

This gets the current value of the identified field.  It overloads the base implementation as follows:

| field name      | description |
| --------------- | ----------- |
| 'idlr'      | The unique numeric key identifying the record. |
| 'latitude'  | it returns the external floating point value in degrees. |
| 'longitude' | it returns the external floating point value in degrees. | 
' 'boundary'    | the longitudes and latitudes are adjusted to only display 6 fractional digits. |



If the requested column does not exist in the record the function returns null.

Next: [$location->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Location::set)