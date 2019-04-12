# new Person($parms)

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

The constructor for an instance of Person takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* null to create a new record.
* `array('id' => integer)` specifies the unique internal numeric key of the record in the table that is to be used to initialize the new instance.  
* `array('idir' => integer)` specifies the unique external numeric key of the record in the table that is to be used to initialize the new instance.  This is the key used by other records to refer to an instance of Person.
* `array('idir' => instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) )` specifies to construct the instance with which the Name is associated.
* `array('idir' => instance of [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child) )` specifies to construct the instance with which the Child is associated.

Examples:
* `$indiv = new Person();` Creates a new individual with all default values.	
* `$indiv = new Person(array('givenname' => 'John', 'surname' => 'Smith', 'gender' => Person::MALE, 'birthd' => '12 Apr 1856', 'deathd' => '23 Nov 1899'));`	Creates a new individual with the specified name, gender and birth and death dates.	
* `$indiv = new Person(array('idir' => 1234));` Creates an instance from an existing record in the database.

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$person->getPerson()](https://github.com/jcobban/Genealogy/wiki/Person::getPerson)
