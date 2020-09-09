# new CitationSet($parms)

Up: [class CitationSet](https://github.com/jcobban/Genealogy/wiki/class-CitationSet)

The constructor for an instance of `CitationSet` takes one parameter: 


| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database records to be associated with this instance.  This is an array. |

$parms may be: 
* an associative array of `fieldname => value pairs` to define the subset of the records in the SQL table that are represented by this instance.  The	 parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses. 
* an array of instances of the [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)
 to be converted into a `RecordSet`. 
* If this parameter is omitted, or is `null`, the object  is empty.  That is `$set->count()` is zero.

The field names that may be specified in the associative array format include:

| field name | description | synonyms |
| ----------- | ----------- | -------- |
| 'idsr'                 | numeric identifier of [Source](https://github.com/jcobban/Genealogy/wiki/class-Source)               |           |
| 'idime'                | numeric identifier of [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) describing the fact or event documented by this Citation | 'idir', 'idmr', 'ider', 'idcr', 'idnx'|
| 'type'                 | type                    |           |
| 'srcdetail'            | detail                  | 'detail'  |
| 'srcprintdetail'       | print detail?           | 'printdetail' |
| 'srcdettext'           | det text                | 'dettext' |
| 'srcprinttext'         | print text?             | 'printtext' |
| 'srcdetnote'           | det note                | 'detnote' |
| 'srcprintnote'         | print note?             | 'printnote' |
| 'srcprint'             | print?                  | 'print'   |
| 'srcsurety'            | surety                  | 'surety'  |
| 'enteredsd'            | entered date yyyymmdd   |           |
| 'enteredd'             | entered date internal   |           |
| 'filingref'            | filing ref              |           |
| 'order'                | order                   |           |
| 'used'                 | used?                   |           |
| 'verified'             | verified?               |           |
| 'content'              | content                 |           |
| 'override'             | override                |           |
| 'overridefootnote'     | override footnote?      |           |
| 'overridesubsequent'   | override subsequent?    |           |
| 'overridebibliography' | override bibliography?  |           |
| 'limit'     | maximum number of entries to return |
| 'offset'    | offset for retrieving part of the response set |
| 'orderby'   | value of the ORDER BY clause to override the default from `class Citation` |
| 'groupby'   | value of the GROUP BY clause |

For example:

```
 $censuses       = new CitationSet(array('IDSR' => $idsr));
```
returns all instances of `Citation` for a particular instance of [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source).

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [class Concession](https://github.com/jcobban/Genealogy/wiki/class-Concession)

