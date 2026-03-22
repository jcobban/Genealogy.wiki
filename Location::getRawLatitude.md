# $location->getRawLatitude()

Up: [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location)

This method returns the internal representation of the latitude of the physical location associated with the instance of `Location`. 

The return value is a double-precision floating point number in the internal format xDDMMSS.ssss where:
| code    | Meaning |
| ------- | ----------------------------------------------------------------------- |
|    x    | is '-' for southern latitudes, omitted for northern latitudes           |                    
|   DD    | is the degrees between 0 and 90                                         |
|   MM    | is the minutes between 0 and 59                                         |
| SS.ssss | is the seconds as floating point                                        |    
| ------- | ----------------------------------------------------------------------- |

Next: [$location->getLongitude()](https://github.com/jcobban/Genealogy/wiki/Location::getLongitude)
