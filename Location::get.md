# $location->get($fieldname)

Up: [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location)

This  returns the value of the identified field.   It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the derived class to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the derived class.  The field name may also be a temporary field defined by assigning a value to it in the [set method](https://github.com/jcobban/Genealogy/wiki/Record::set). This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |

It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'latitude'  | Returns the value as a floating point number in degrees. |
| 'longitude'  | Returns the value as a floating point number in degrees. |
| 'boundary'   | The latitude and longitude values from the database record is displayed with only 6 digits after the decimal point. |
| 'county'          | County name. If the value of 'location' is of a form "..., $name, SS, CC" where `new County(array('domain' => "CCSS", 'name' => $name)->isExisting()` is true then field 'county' is set to $name. |
| 'searchname'      | Geo-location search name.  This is constructed from 'location' to create a value which optimizes the Google Maps™ geolocation algorithm. In particular Google Maps™ does not, as of 2020, interpret rural property descriptions and only includes county names as part of the search if they are explicitly identified as county names by the insertion of " county" after the name of the county. |


Next: [$location->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Location::set)
