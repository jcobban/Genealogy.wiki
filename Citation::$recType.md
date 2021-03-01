Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This static array contains a translation from the value of the `'type'` field to the type of `Record` containing the details of the fact or Event which is documented by this `Citation`. Each element in this array contains a string:

| value  | Record Class |
| ------ | ------------ |
| 'IDIR' | class Person |
| 'IDNX' | class Name   |
| 'IDCR' | class Child  |
| 'IDMR' | class Family |
| 'IDER' | class Event  |
| 'IDTD' | class ToDo   |

```php
    $recType           = Citation::$recType;
    if (array_key_exists($type, $recType))
        $keyname       = $recType[$type];
    else
        $keyname       = null;
```


Next: [Citation::$recType](https://github.com/jcobban/Genealogy/wiki/Citation::$recType)