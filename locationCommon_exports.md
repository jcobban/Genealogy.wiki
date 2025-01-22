# locationCommon.js exports

Up: [Location Services](https://github.com/jcobban/Genealogy/wiki/Javascript-Location-Services)

The module `locationCommon.js` exports the following resources:

1. [class Boundary](https://github.com/jcobban/Genealogy/wiki/class_Boundary) implements the behaviour of a geographic region of a linear location as displayed on a map.
2. [table evtLocAbbrs](https://github.com/jcobban/Genealogy/wiki/evtLocAbbrs) is used for standardizing the contents of a location field
3. [map](https://github.com/jcobban/Genealogy/wiki/location_map) is an instance of google.maps.Map
4. [geocoder](https://github.com/jcobban/Genealogy/wiki/location_geocoder) is an instance of google.maps.geocoder
5. [function initMap](https://github.com/jcobban/Genealogy/wiki/location_initMap) is a function invoked once the google.maps functionality is loaded
6. [function showMap(event)](https://github.com/jcobban/Genealogy/wiki/location_showMap) is a function to handle clicking on a button to display a map of a Location, Address, or Temple
6. [function displayMap(latlng, locn, button)](https://github.com/jcobban/Genealogy/wiki/location_displayMap) is a function to layout and display a Google map centred on `latlng`, with location name `locn`, for the button `button`.
6. [function locationChanged(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-locationChanged) Take action when the user changes a field containing a location  name to implement assists such as converting to upper case, expanding abbreviations, and completing short form names.


Next: [function locationChanged(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-locationChanged)