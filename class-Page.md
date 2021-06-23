Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Page.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Census Page  table (Pages).  Each entry in this table contains the description of a Page within a Census enumeration division as represented by an instance of [SubDistrict](https://github.com/jcobban/Genealogy/wiki/class-SubDistrict).  Application code generally obtains instances of Page through the factory methods [$subdistrict->getPage($pagenum)](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPage) and [$subdistrict->getPages()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getPages).

## Fields
This record presents the following fields:

| Page              | description             | synonyms    |
| ----------------- | ----------------------- | ----------- |
| 'census'          | census identifier       | ''censusid' |
| 'distid'          | district identifier     | 'did', 'district' |
| 'sdid'            | sub-district identifier | 'id', 'sd', 'subdistrict' |
| 'div'             | division identifier     | 'division'  |
| 'sched'           | schedule                | 'schedule'  |
| 'pagenum'         | page number             | 'page'      |
| 'population'      | Number of individuals recorded by the enumerator on this page.  If no image has been preserved for this page this is 0.  |  |
| 'image'           | URL of page containing an image of the original page.  If not image has been preserved this is 'none'. |  |
| 'transcriber'     | user name of transcriber |  |
| 'proofreader'     | user name of proofreader |  |


### Table of Contents
* [new Page($parms)](https://github.com/jcobban/Genealogy/wiki/new-Page)
* [$page->getLine($linenum)](https://github.com/jcobban/Genealogy/wiki/Page::getLine)
* [$page->isValid()](https://github.com/jcobban/Genealogy/wiki/Page::isValid)
* [$page->save()](https://github.com/jcobban/Genealogy/wiki/Page::save)

Next: [class PageSet](https://github.com/jcobban/Genealogy/wiki/class-PageSet)
