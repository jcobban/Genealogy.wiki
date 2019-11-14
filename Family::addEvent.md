# $family->addEvent($xml)

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

This method is used to create a new instance of [`class Event`](https://github.com/jcobban/Genealogy/wiki/class-Event) associated with this instance of `Family`.

It has one optional parameter:

| parameter | description |
| --------- | ----------- |
| $xml      | This is a `boolean` value. If the parameter is omitted it is treated as `false`.  If it is `true` then XML output is generated containing the SQL command used to create the instance of Event. |

This returns an `Event` associated with this `Family` which needs to be completed.  .  

Next: [$family->getStatus()](https://github.com/jcobban/Genealogy/wiki/Family::getStatus)