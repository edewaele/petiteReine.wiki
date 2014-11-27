#About locales
Each instance of the application may support several languages, or only one, it is yours to decide.

You may wish to customise that locales either to translate the app into another language, or customise the labels in the currently available languages.

Actually, the localisation system is quite crude, it does not use a serious library, such as `gettext`, but the label customisation is quick and straight-forward (edit one configuration file).

Every locale is made of three files, in a subdirectory of ''locale'' : 
* _labels.php_: the strings used in the whole application
* _help.html_: contents of the help section
* _about.php_: contents of the _About_ dialog, this is where you state who you are, and why you made this map available

#Setting labels
The file _labels.php_ contains one PHP array, with codes such as "panel.help" and values such as "Caption / Help". To change a label, all you have to do is change the value between quotes and refresh the webpage. 

## Parking type and attributes
The values with keys in _map.parking.***_ define the pieces of text that are displayed in parking popups.

When the application was written, only three types of bicycle parking were considered: stands, shed and wall loops, because other type do not exist in the author's city. You can expand the list to fit your own needs, the key here is the value of _bicyce_parking_ in OpenStreetMap.  
```
'map.parking.type'=>array(
		'stands'=> 'Stands',
		'shed' => 'Shed',
		'wall_loops'=>'Wall loops',
		'empty' => 'Unknown type',// 
		'other' => 'Other type'// 
),
```

_map.parking.coveredLabel_ displays the information contained in OSM's key ''covered''.

The access rules (key _access_ in OpenStreetMap) are displayed according to two arrays :
* _map.parking.accessLabel_: labels for parking with no _operator_ values set
* _map.parking.accessLabelWithOpr_ : labels that mention the operator when the key _operator_ is set in OpenStreetMap, the operator name is represented by "%s"

## Statistics
The values with keys in _stats.***_ define the labels to display in the _Statistcs_ box.

For instance, to customise the list of parking types, you have to edit _stats.byType_. Just like in the popups, only stands, wall loops and shed were taken in account. The two values ("%s") are the numbers of spaces and parkings.

```
'stats.byType'=>array(
		"stands"=>"%s spaces on stands (%s)",
		"wall_loops"=>"%s spaces on wall loops (%s)",
		"shed"=>"%s spaces in sheds (%s)",
		"other"=>"%s spaces in other parking types (%s)",
		"unknown"=>"%s spaces in parkings of unknown type (%s)"
)
```

#Managing locales
The file _conf.php_ defines the list of locales available in `$LOCALES`. This array associates a language code (such as _fr_) to a subdirectory of _locale_ (eg. _fr-fr'_) that contains the three files cited above.

```
$LOCALES = array(
	'fr'=>'fr-fr',
	'default'=>'default'
);
```

According to the language settings of the client, their preferred language will be used if available. If none of their languages matches our list, the ''default'' locale will be used (English).

If you do not want to bother with languages, you can remove all options, except _default_. The files in _locale/default_ will be used all the time.

`$LOCALES = array('default'=>'default');`