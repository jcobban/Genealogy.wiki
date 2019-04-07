# new Death($parms)

Up: [class Death](https://github.com/jcobban/Genealogy/wiki/class-Death)

The constructor for an instance of Death takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('d_regdomain' => domainid, 'd_regyear'	=> year,'d_regnum' => integer)` specifies the unique key of the record in the table that is to be used to initialize the new instance.  The value assigned to 'd_regdomain' may either be a string containing the identifier of the Domain, for example 'CAON', or an instance of [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain).


The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$death->getName()](https://github.com/jcobban/Genealogy/wiki/Death::getName)
