# new Surname($parms)

Up: [class Surname](https://github.com/jcobban/Genealogy/wiki/class-Surname)

The constructor for an instance of Surname takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('surname' => $surname)` specifies the unique surname value of the record in the table that is to be used to initialize the new instance.  


The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$surname->getIdnr()](https://github.com/jcobban/Genealogy/wiki/Surname::getIdnr)
