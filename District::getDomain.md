# $district->getDomain($lang)

Up: [class District](https://github.com/jcobban/Genealogy/wiki/class-District)

This factory method returns the instance of [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain) that this District is defined under.  For a Canadian census this represents a province.  This method has one optional parameter:

| parameter | description  |
| --------- | ------------ |
| $lang     | a [BCP 47](https://tools.ietf.org/html/bcp47) localization identifier.  The default is 'en' for generic English. |

Next: [$district->getSubDistricts()](https://github.com/jcobban/Genealogy/wiki/District::getSubDistricts)

