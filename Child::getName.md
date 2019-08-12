# $child->getName($options)

Up: [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child)

This method returns the descriptive name of the Child from the current record. This consists of the name of the Child plus the name of the parents.  For example `"Bill Smith child of John Smith and Mary Jones"` or `"Bill Smith (1880 - 1935) child of John Smith (1845 - 1915) and Mary Jones (1848 - 1932)"`.  Note that the returned value is in English. 

This method accepts one parameter:

| parameter   | contents                   |
| ----------- | -------------------------- |
| $options    | bit-mask of options        |

The options have symbolic names:

| name                      | action                        |
| ------------------------- | ----------------------------- |
| Child::NAME_INCLUDE_DATES | include birth and death dates |
| Child::NAME_SURNAME_FIRST | put surname first		    |
| Child::NAME_INCLUDE_MDATE | include marriage date         |

Next: [$census->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Census::get)
