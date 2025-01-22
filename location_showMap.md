# locationCommon.js function showMap

Up: [locationCommon exports](https://github.com/jcobban/Genealogy/wiki/locationCommon_exports)

`showMap(event)` is an event handler function called when a button is clicked to request display of a map associated with a page.  It collects information from fields in the form containing the button to identify the map to be displayed.  In particular it looks for fields with the following names:

| element name | contents |
| ------------ | ---------- |
| Latitude     | latitude between -90 and +90 as a floating point constant |
| Longitude    | longitude between -180 and +180 as a floating point constant |
| Location     | string containing addressing information for a `Location` object |
| Address      | string containing addressing information for an `Address` object or Temple object |
| Zoom         | integer to specify the zoom level of the map.  If this is an `<input type="hidden">` or an `<input type="text" readonly="readonly">` then the map will be read only |
| Address1     | Address1 |
| Address2     | Address2 |
| City         | City |
| State        | State  or Province |
| Country      | Country |

If both Latitude and Latitude are supplied then the map is centred on the location.  Otherwise the other fields, except Zoom, are used to construct a string which will be interpreted by the Geocoder to obtain the latitude and longitude.

Next: [function displayMap(latLng, locationname, button)](https://github.com/jcobban/Genealogy/wiki/location_displayMap)