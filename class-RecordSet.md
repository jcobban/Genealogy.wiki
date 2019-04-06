Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/RecordSet.inc)

This is a base class that implements common functionality for accessing a set of instances of a class derived from [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record).  An instance of class RecordSet can generally be used anywhere that an array can be used. In particular a RecordSet can be iterated over using foreach, and a recordSet can be passed to [$tag‑>update](https://github.com/jcobban/Genealogy/wiki/TemplateTag::update).

## Extended By
* [class BirthSet](https://github.com/jcobban/Genealogy/wiki/class-BirthSet)
* [class CensusLineSet](https://github.com/jcobban/Genealogy/wiki/class-CensusLineSet)
* [class CensusSet](https://github.com/jcobban/Genealogy/wiki/class-CensusSet)
* [class CitationSet](https://github.com/jcobban/Genealogy/wiki/class-CitationSet)
* [class CountyMarriageReportSet](https://github.com/jcobban/Genealogy/wiki/class-CountyMarriageReportSet)
* [class CountyMarriageSet](https://github.com/jcobban/Genealogy/wiki/class-CountyMarriageSet)
* [class CountySet](https://github.com/jcobban/Genealogy/wiki/class-CountySet)
* [class DomainSet](https://github.com/jcobban/Genealogy/wiki/class-DomainSet)
* [class DontMergeEntrySet](https://github.com/jcobban/Genealogy/wiki/class-DontMergeEntrySet)
* [class MarriageSet](https://github.com/jcobban/Genealogy/wiki/class-MarriageSet)
* [class PageSet](https://github.com/jcobban/Genealogy/wiki/class-PageSet)
* [class PersonSet](https://github.com/jcobban/Genealogy/wiki/class-PersonSet)
* [class SubDistrictSet](https://github.com/jcobban/Genealogy/wiki/class-SubDistrictSet)
* [class TownshipSet](https://github.com/jcobban/Genealogy/wiki/class-TownshipSet)
* [class UserSet](https://github.com/jcobban/Genealogy/wiki/class-UserSet)

## Table of Contents

* [new RecordSet($tableName, $parameters, $fields)](https://github.com/jcobban/Genealogy/wiki/new-RecordSet)
* [$recordSet->getInformation()](https://github.com/jcobban/Genealogy/wiki/RecordSet::getInformation)
* [$recordSet->count()](https://github.com/jcobban/Genealogy/wiki/RecordSet::count)
* [foreach($recordSet as $key => $record)](https://github.com/jcobban/Genealogy/wiki/RecordSet::foreach)
* [$recordSet[$index]](https://github.com/jcobban/Genealogy/wiki/RecordSet::subscripting)
* [$recordSet->getDistinct($field)](https://github.com/jcobban/Genealogy/wiki/RecordSet::getDistinct)
* [$recordSet->delete($xml)](https://github.com/jcobban/Genealogy/wiki/RecordSet::delete)
* [$recordSet->update($setparms, $xml, $simulate, $order)](https://github.com/jcobban/Genealogy/wiki/RecordSet::update)
* [$recordSet->getWhere()](https://github.com/jcobban/Genealogy/wiki/RecordSet::getWhere)
* [$recordSet->getWhereCommon($fldname, $value)](https://github.com/jcobban/Genealogy/wiki/RecordSet::getWhereCommon)
* [$recordSet->getWhereInt($fldname, $value)](https://github.com/jcobban/Genealogy/wiki/RecordSet::getWhereInt)
* [$recordSet->getWherePattern($fldname, $value)](https://github.com/jcobban/Genealogy/wiki/RecordSet::getWherePattern)
* [$recordSet->getSurnameChk($value)](https://github.com/jcobban/Genealogy/wiki/RecordSet::getSurnameChk)
* [$recordSet->rewind()](https://github.com/jcobban/Genealogy/wiki/RecordSet::rewind)
* [$recordSet->table](https://github.com/jcobban/Genealogy/wiki/RecordSet::table)
* [$recordSet->externalName](https://github.com/jcobban/Genealogy/wiki/RecordSet::externalName)
* [$recordSet->information](https://github.com/jcobban/Genealogy/wiki/RecordSet::information)
* [$recordSet->parms](https://github.com/jcobban/Genealogy/wiki/RecordSet::parms)
* [$recordSet->offset](https://github.com/jcobban/Genealogy/wiki/RecordSet::offset)
* [$recordSet->limit](https://github.com/jcobban/Genealogy/wiki/RecordSet::limit)
* [$recordSet->where](https://github.com/jcobban/Genealogy/wiki/RecordSet::where)
* [$recordSet->sqlParms](https://github.com/jcobban/Genealogy/wiki/RecordSet::sqlParms)

Next: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)
