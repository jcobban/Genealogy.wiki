# $event->get($fieldname)

Up: [class CensusLine](https://github.com/jcobban/Genealogy/wiki/class-Event)

The method get takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $fieldname | string that identifies the field whose value is to be returned. |

This gets the current value of the identified field.  It overloads the base implementation as follows:

| field name      | description |
| --------------- | ----------- |
| 'desc'          | if the value of the field is null returns '' |
| 'description'   | if the value of the field is null returns '' |
| 'kind'          | if there is no column 'kind', which is true for records copied from Legacy Family Tree, return 0 which indicates a Location rather than a Temple. |

If the requested column does not exist in the record the function returns null.

Next: [$event->set()](https://github.com/jcobban/Genealogy/wiki/Event::set)
