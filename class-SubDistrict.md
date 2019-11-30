# class SubDistrict

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/SubDistrict.inc)

This class is derived from [`Record`](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the SubDistricts table (SubDistricts).  Each entry in this table contains the description of an enumeration division in a Census of Canada.

## Fields
This record presents the following fields:

| name                  | description             | synonyms |
| --------------------- | ----------------------- | -------- |
| 'sd_census'	        | census identifier       | 'census', 'censusid' |
| 'sd_distid'	        | district identifier     | 'distid', 'dist'. 'district' |
| 'sd_id'	        | sub-district identifier | 'id', 'sdid', 'subdist', 'subdisti', 'subdistid' |
| 'sd_div'		| division                | 'div', 'division' |
| 'sd_sched'		| schedule identifier     | 'sched', 'schedule' |
| 'sd_name'		| name                    | 'name'   |
| 'sd_pages'		| number of pages         | 'pages'  |
| 'sd_page1'		| first page number       | 'page1'  |
| 'sd_population'	| population              | 'population' |
| 'sd_lacreel'		| LAC reel number         | 'lacreel' |
| 'sd_ldsreel'		| LDS reel number         | 'ldsreel' |
| 'sd_imagebase'	| image base              | 'imagebase' |
| 'sd_relframe'		| relative frame          | 'relframe' |
| 'sd_framect'		| frame count             | 'framect' |
| 'sd_bypage'		| page increment          | 'bypage' |
| 'sd_remarks'		| remarks                 | 'remarks' |
| 'd_name'              | name of the District in English |          |
| 'd_nom'               | name of the District in French  |          |
| 'd_province'          | province code           |          |

The last three fields are obtained from the associated instance of [`class District`](https://github.com/jcobban/Genealogy/wiki/class-District).
### Table of Contents
* [new SubDistrict($parms)](https://github.com/jcobban/Genealogy/wiki/new-SubDistrict)
* [$subdistrict->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::get)
* [$subdistrict->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::set)
* [$subdistrict->getCensus()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getCensus)
* [$subdistrict->getDistrict()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getDistrict)
* [$subdistrict->getDefaultImage($page)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getDefaultImage)
* [$subdistrict->getPage($page)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPage)
* [$subdistrict->getPrevSearch()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPrevSearch)
* [$subdistrict->getPrevSD()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPrevSD)
* [$subdistrict->getPrevDiv()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPrevDiv)
* [$subdistrict->getPrevSubDist()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPrevSubDist)
* [$subdistrict->getNextSearch()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getNextSearch)
* [$subdistrict->getNextSD()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getNextSD)
* [$subdistrict->getNextDiv()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getNextDiv)
* [$subdistrict->getNextSubDist()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getNextSubDist)
* [$subdistrict->getPages()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPages)
* [$subdistrict->getStatistics()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getStatistics)
* [$subdistrict->save($xml)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::delete)
* [$subdistrict->delete($xml)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::save)


Next: [new SubDistrict($parms)](https://github.com/jcobban/Genealogy/wiki/new-SubDistrict)
