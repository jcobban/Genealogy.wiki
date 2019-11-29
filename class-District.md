# class District

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/District.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Districts table (Districts).  Each entry in this table contains the description of a District in a Census, which in Canada, post-Confederation, is a federal electoral district.

## Fields
This record presents the following fields:

| name              | description   | synonyms |
| ----------------- | ------------- | -------- |
| 'd_census'        | census identifier      | 'census','censusid'       |
| 'd_id'            | numeric identifier     | 'id','distid','district'  |
| 'd_name'          | district name          | 'name'                    |
| 'd_nom'           | nom de la district     | 'nom'                     |
| 'd_province'      | province code          | 'province','prov','provcode' |
| 'd_population'    | population of district | 'population'              |
| 'd_transcribed'   | number of lines transcribed   | 'transcribed'             |
| 'd_sdcount'       | count of sub-districts | 'sdcount'        |
| 'd_fcount'        | count of image frames  | 'fcount'                |

The last two fields are filled in by the constructor from information in the SubDistricts table.

### Table of Contents
* [new District($parms)](https://github.com/jcobban/Genealogy/wiki/new-District)
* [$district->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/District::get)
* [$district->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/District::set)
* [$district->save($xml)](https://github.com/jcobban/Genealogy/wiki/District::delete)
* [$district->delete($xml)](https://github.com/jcobban/Genealogy/wiki/District::save)
* [$district->getPrev()](https://github.com/jcobban/Genealogy/wiki/District::getPrev)
* [$district->getNext()](https://github.com/jcobban/Genealogy/wiki/District::getNext)
* [$district->getCensus()](https://github.com/jcobban/Genealogy/wiki/District::getCensus)
* [$district->getDomain($lang)](https://github.com/jcobban/Genealogy/wiki/District::getDomain)
* [$district->getSubDistricts()](https://github.com/jcobban/Genealogy/wiki/District::getSubDistricts)
* [$district->getStatistics()](https://github.com/jcobban/Genealogy/wiki/District::getStatistics)
* [$district->getPrevDistrict()](https://github.com/jcobban/Genealogy/wiki/District::getPrevDistrict)
* [$district->getNextDistrict()](https://github.com/jcobban/Genealogy/wiki/District::getNextDistrict)
* [$district->synchPopulation()](https://github.com/jcobban/Genealogy/wiki/District::synchPopulation)


Next: [new District($parms)](https://github.com/jcobban/Genealogy/wiki/new-District)
