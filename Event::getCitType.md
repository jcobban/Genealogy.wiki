# $event->getCitType()

Up: [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event)

This method returns the Citation type constant required to create instances of [Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation) for the current Event.
```php
        $ider	        = $event['ider'];
        $citType	= $event->getCitType();
        $citParms	= array('idime'			=> $ider,
                                'type'			=> $citType);
        $citations	= new CitationSet($citParms);
 ```

Next: [$event->getCitations()](https://github.com/jcobban/Genealogy/wiki/Event::getCitations)