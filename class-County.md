# class County

Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the County  table (Countys).  Each entry in this table contains the description of a County.

## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'domain'       | domain        | 'cc', 'countrycode', 'province' |
| 'code'         | code          | 'county' |
| 'name'         | name          |  |
| 'startyear'    | start year    |  |
| 'endyear'      | end year      |  |	

Note that 'cc' and 'countrycode' are the first 2 characters of 'domain' and 'province' runs from the 3rd character to the end of 'domain'.

### Table of Contents
* [new County($parms)](https://github.com/jcobban/Genealogy/wiki/new-County)
* [$county->getName()](https://github.com/jcobban/Genealogy/wiki/County::getName)
* [$county->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/County::get)
* [$county->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/County::set)
* [$county->save($xml)](https://github.com/jcobban/Genealogy/wiki/County::delete)
* [$county->delete($xml)](https://github.com/jcobban/Genealogy/wiki/County::save)

Next: [new County($parms)](https://github.com/jcobban/Genealogy/wiki/new-County)
