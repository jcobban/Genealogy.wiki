# new MarriageSet($parms)

Up: [class MarriageSet](https://github.com/jcobban/Genealogy/wiki/class-MarriageSet)

The constructor for an instance of MarriageSet takes one parameter: 


| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database records to be associated with this instance.  This is an associative array. |

`$parms` may be:
* An associative array of `fieldname => value` pairs to define the subset of the	 records in the SQL table that are represented by this instance.  The parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses. 
* The parameter can also be an array of instances of the `class Marriag`e to be converted into a `RecordSet`. 
* If this parameter is omitted, or `null`, the object c  is empty.  That is `$set->count()` is zero.

In addition to the fields in the `Marriage` and `MarriagIndi` records there are additional field names:

| fieldname | description |
| --------- | ----------- |
| inchusband  | include Groom instances of MarriageIndi in the search.  This parameter is only checked for presence. The value is ignored. |
| incwife     | include Bride instances of MarriageIndi in the search.  This parameter is only checked for presence. The value is ignored. |
| incminister | include Minister instances of MarriageIndi in the search.  This parameter is only checked for presence. The value is ignored. |
| range       | range on calculated birth years. An integer between 1 and 50. |
| 'limit'     | maximum number of entries to return |
| 'offset'    | offset for retrieving part of the response set |
| 'orderby'   | value of the ORDER BY clause to override the default from `class DontMergeEntry` |
| 'groupby'   | value of the GROUP BY clause |




The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$marriageset->getSummary()](https://github.com/jcobban/Genealogy/wiki/MarriageSet::getSummary)
