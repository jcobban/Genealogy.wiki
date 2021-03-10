# $record->toJson($print, $options)

Up: [class FamilyTree](https://github.com/jcobban/Genealogy/wiki/class-FamilyTree)

This method emits a [JavaScript Object Notation (JSON)](https://www.json.org/) representation of the object  The function  returns the generated JSON document as a string.   This is used by many PHP scripts, in particular those that permit Javascript to use AJAX to retrieve the contents of a database record for dynamic display to the user. JSON is the most convenient form for the representation of an object in data sent from the server to the browser because it can be trivially converted into a JavaScript object.

| parameter | description |
| --------- | ----------- |
| $print    | If this is omitted or `true` the JSON document is also sent to output.  For compatibility with classes which support an associative array of settings this can also be specified as `array('print' => true/false)`. |
| $options  | This contains a bit mask which is used by derived classes and is declared here only because of the requirement that the signature of overloaded functions in derived classes must match the signature of the base implementation. |

This produces something like:

```json
{	"Compiler0":	"13 Dec 2009",
	"Compiler1":	"",
	"Compiler2":	"",
	"Compiler3":	"",
	"Compiler4":	"",
	"Compiler5":	"",
	"Compiler6":	"",
	"Compiler7":	"",
	"Compiler8":	"",
	"Compiler9":	"",
	"cReturn0":	" 0",
	"cReturn1":	" 0",
	"cReturn2":	" 0",
	"FileDesc":	" ",
	"IDIRHead":	" 0",
	"IDIRLast":	" 0",
	"IDMRHead":	" 0",
	"IDMRLast":	" 0",
	"IVWhoLast":	" 0",
	"Language":	"EnglishCA",
	"LegacyVer":	"7.4.0.45",
	"MLIDBook":	" 0",
	"MLIDLast":	" 0",
	"MLWhoLast":	" 0",
	"mReturn0":	" 0",
	"mReturn1":	" 0",
	"mReturn2":	" 0",
	"NLIDBook":	" 0",
	"NLIDLast":	" 30357",
	"NLWhoLast":	" 0",
	"NoHolesIR":	"-1",
	"NoHolesMR":	"-1",
	"SLIDBook":	" 0",
	"SLIDLast":	" 57014",
	"SLWhoLast":	" 0",
	"TagDesc10":	"",
	"TagDesc2":	"",
	"TagDesc3":	"",
	"TagDesc4":	"",
	"TagDesc5":	"",
	"TagDesc6":	"",
	"TagDesc7":	"",
	"TagDesc8":	"",
	"TagDesc9":	"",
	"TempleVer":	"005",
	"UseDelIR":	"-1",
	"Version":	"7k"
}

```

Next: [class LegacyDate](https://github.com/jcobban/Genealogy/wiki/class-LegacyDate)
