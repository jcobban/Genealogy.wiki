# $address->get($fieldname)

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This gets the current value of the identified field.  It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the derived class to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the derived class.  The field name may also be a temporary field defined by assigning a value to it in the [set method](https://github.com/jcobban/Genealogy/wiki/Record::set). This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |

It overloads the base implementation as follows:

| field name       | description |
| ---------------- | ----------- |
| 'givenname'      | returns `$person->getPriName()->get('givenname')` |
| 'surname'        | returns `$person->getPriName()->get('surname')` |
| 'prefix'         | returns `$person->getPriName()->get('prefix')` |
| 'soundslike'     | returns `$person->getPriName()->get('soundslike')` |
| 'userref'        | returns `$person->getPriName()->get('userref')` |
| 'name'           | returns `$person->getPriName()->getName()` |

	



Next: [$person->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Person::set)
