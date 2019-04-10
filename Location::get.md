# $location->set($fieldname, $value)

Up: [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location)

This changes the value of the identified field and returns the former value. It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'latitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'longitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'location'   | The fields 'shortname', 'sortedlocation', and 'zoom' are initialized to follow the same rules described [above](https://github.com/jcobban/Genealogy/wiki/class-Location) for the class. |



Next: [$location->toString()](https://github.com/jcobban/Genealogy/wiki/Location::toString)
