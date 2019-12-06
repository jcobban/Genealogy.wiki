# $family->getName($options)

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

This method returns the name of the Family from the current record.  This extends [Record::getName](https://github.com/jcobban/Genealogy/wiki/Record::getName). This has one parameter:

| parameter | description |
| --------- | ----------- |
| $options  | Associative array |

The associative array supports the following options:

| option    | description |
| --------- | ----------- |
| 'includeDate'	 | if omitted or `false` do not include date of marriage |
| 'connector'	 | conjunction between spouse names, default 'and'     |
| 'dateprefix'	 | prefix before marriage date, default 'on'		|
| 'locprefix'	 | prefix before marriage location, default 'at' |

Next: [$family->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Family::get)
