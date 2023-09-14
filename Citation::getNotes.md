# Citation::getNotes

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This method returns the contents of the `srcDetailNote` field which contains notes about the transcriber's interpretation of the documentary source that contains the information to support the event or fact cited.  This method uses the widely used name `getNotes` for consistency with other record classes.

```php
    $notes           = $citation->getNotes();
```

The return value is a string.  If the value of the `srcDetailNote` field is null, this returns an empty string.



Next: [$citation->getOrder()](https://github.com/jcobban/Genealogy/wiki/Citation::getOrder)