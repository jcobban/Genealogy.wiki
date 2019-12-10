Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Page.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Page  table (Pages).  Each entry in this table contains the description of a Page within a Census enumeration division as represented by an instance of [SubDistrict](https://github.com/jcobban/Genealogy/wiki/class-SubDistrict).  Application code generally obtains instances of Page through the factory methods [$subdistrict->getPage($pagenum)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPage) and [$subdistrict->getPages()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPages).

## Fields
This record presents the following fields:

| Page           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'pt_census'       | census identifier       | 'census', 'censusid' |
| 'pt_distid'       | district id        | 'distid', 'did', 'district' |
| 'pt_sdid'         | subdistrict id          | 'sdid', 'id', 'sd', 'subdistrict' |
| 'pt_div'          | division id           | 'div', 'division' |
| 'pt_sched'        | schedule         | 'sched', 'schedule' |
| 'pt_page'         | page number   | 'page' |
| 'pt_population'   | population    | 'population' |
| 'pt_image'        | image URL     | 'image' |
| 'pt_transcriber'  | transcriber's user name   | 'transcriber' |
| 'pt_proofreader'  | proofreader's user name   | 'proofreader' |


### Table of Contents
* [new Page($parms)](https://github.com/jcobban/Genealogy/wiki/new-Page)

Next: [class PageSet](https://github.com/jcobban/Genealogy/wiki/class-PageSet)
