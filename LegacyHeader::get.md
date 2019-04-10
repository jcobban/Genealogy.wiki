# $header->get($item)

Up: [class LegacyHeader](https://github.com/jcobban/Genealogy/wiki/class-LegacyHeader)

This method returns the setting value associated with a particular item identifier.   It takes one parameter:

| parameter | description |
| --------- | ----------- |
| $item     | the string identifier of the item whose setting value is to be returned. |

Since the base class Record supports the interface ArrayAccess which exploits the get method you can also access items by `$header[$item]`.

Next: [foreach($header as $item => $setting)](https://github.com/jcobban/Genealogy/wiki/LegacyHeader::foreach)

