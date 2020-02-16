# $source->getName($options)

Up: [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source)

This method returns the descriptive name of the `Source`.  This exists to extend [Record::getName](https://github.com/jcobban/Genealogy/wiki/Record::getName).

The parameter exists only for compatibility with the base implementation.

The return value is a string containing the contents of the `"srcname"` field.

For example:
```
    $source           = new Source(array('idsr' => 504));
    print $source->getName() . "\n";
```

Next: [$source->get($field)](https://github.com/jcobban/Genealogy/wiki/Source::get)

