# new Domain($parms)

Up: [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain)

The constructor for an instance of Domain takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('domain' => string, 'language' => string)` specifies the unique keys of the record in the table that is to be used to initialize the new instance.  If 'domain' is omitted the default is 'CA-ON' for Ontario, Canada.  If 'language' is omitted the default is 'en' for English, so if both are omitted or if the constructor is called with no parameters this creates the English entry for Ontario, Canada.
* The domain may be identified by separate country code and state/province identifiers, for example: `array('cc' => 'US', 'state' => 'AK', 'lang' => 'en')`.  The country code value may either be a two-character string or an instance of class Country.  Again the language parameter defaults to English.

If there is no matching record in the database `$domain->isExisting()` returns false.

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$domain->getName()](https://github.com/jcobban/Genealogy/wiki/Domain::getName)
