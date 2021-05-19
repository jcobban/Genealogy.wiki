# new CountyMarriage($parms)

Up: [class CountyMarriage](https://github.com/jcobban/Genealogy/wiki/class-CountyMarriage)

The constructor for an instance of CountyMarriage takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('domain' => $domain, 'volume' => $volume, 'report' => $report, 'item' => $item, 'role' => $item)` specifies the unique identification of the record in the table that is to be used to initialize the new instance or the identification of a new record to be created.  

Note that `$domain` may be either the unique character string identifier of an instance of [`class Domain`](https://github.com/jcobban/Genealogy/wiki/class-Domain) or else an instance of [`class Domain`](https://github.com/jcobban/Genealogy/wiki/class-Domain)

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$countymarriage->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/CountyMarriage::set)
