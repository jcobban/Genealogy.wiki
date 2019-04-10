# $location->get($fieldname)

Up: [class CensusLine](https://github.com/jcobban/Genealogy/wiki/class-Location)

The method get takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $fieldname | string that identifies the field whose value is to be returned. |

This gets the current value of the identified field.  It overloads the base implementation as follows:

| field name      | description |
| --------------- | ----------- |
| 'district'      | The district number is returned either as an integer or as a number with a non-zero fractional part |


If the requested column does not exist in the record the function returns null.

Next: [$location->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Location::set)