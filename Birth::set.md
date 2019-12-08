# $birth->set($fieldname, $value)

Up: [class Birth](https://github.com/jcobban/Genealogy/wiki/class-Birth)

This method changes the value of a specified field and returns the former value of the field.    It has two parameters: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the derived class to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the derived class.  The field name may also be a temporary field defined by assigning a value to it in this method. This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |
| $value    | The new value to assign to the field. | 

This is overloaded as follows:

| field name | action |
| ---------- | ------ |
| 'b_regdomain'      | throw exception. Cannot be changed. |
| 'b_regyear'        | throw exception. Cannot be changed. |
| 'b_regnum'         | throw exception. Cannot be changed. |
| 'b_surnamesoundex' | throw exception. Cannot be changed. |
| 'b_changedby'      | throw exception. Cannot be changed. |
| 'b_changedate'     | throw exception. Cannot be changed. |
| 'b_calcbirth'      | throw exception. Cannot be changed. |
| 'b_birthdate'      | computes 'b_calcbirth'              |
| 'b_msvol'          | If supplied value is not numeric, set to 0. |
| 'b_idir'           | If supplied value is not numeric, set to 0. |
| 'b_originalvolume' | If supplied value is not numeric, set to 0. |
| 'b_originalpage'   | If supplied value is not numeric, set to 0. |
| 'b_originalitem'   | If supplied value is not numeric, set to 0. |

Next: [$birth->save($xml)](https://github.com/jcobban/Genealogy/wiki/Birth::save)
