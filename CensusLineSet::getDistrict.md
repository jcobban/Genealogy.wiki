# $lineset->getDistrict()

Up: [class CensusLineSet](https://github.com/jcobban/Genealogy/wiki/class-CensusLineSet)

This factory method returns instance of [class District](https://github.com/jcobban/Genealogy/wiki/class-District) corresponding to the district parameter passed to the constructor. If that parameter was a reference to an instance of District, then this returns that same instance, otherwise it constructs an instance based upon the census and district identifiers.  Note that if an array of district identifiers was passed then this returns the instance of District corresponding to the first entry in the array.

Next: [$lineset->getSubDistrict()](https://github.com/jcobban/Genealogy/wiki/CensusLineSet::getSubDistrict)
