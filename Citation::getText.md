# Citation::getText

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This method returns the contents of the `srcDetailText` field which contains a textual quotation from the documentary source that contains the information to support the event or fact cited.

```php
    $text           = $citation->getText();
```

The return value is a string.  If the value of the `srcDetailText` field is null, this returns an empty string.



Next: [$citation->getNotes()](https://github.com/jcobban/Genealogy/wiki/Citation::getNotes)