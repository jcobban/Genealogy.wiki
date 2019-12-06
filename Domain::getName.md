# $domain->getName($options)

Up: [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain)

This method returns the name of the `Domain` from the current record.  This extends [Record::getName](https://github.com/jcobban/Genealogy/wiki/Record::getName).  It has one optional parameter:

| parameter | description |
| --------- | ----------- |
| $options  | If this is even, including zero, or omitted then the method returns the value of the `'name'` field.  If it is odd, including 1, then it returns "country name: name". |

Next: [$domain->get($fldname)](https://github.com/jcobban/Genealogy/wiki/Domain::get)

