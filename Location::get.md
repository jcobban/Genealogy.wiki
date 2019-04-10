# $location->get($fieldname)

Up: [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location)

This  returns the value of the identified field. It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'latitude'  | Returns the value as a floating point number in degrees. |
| 'longitude'  | Returns the value as a floating point number in degrees. |
| 'boundary'   | The latitude and longitude values from the database record is displayed with only 6 digits after the decimal point. |



Next: [$location->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Location::set)
