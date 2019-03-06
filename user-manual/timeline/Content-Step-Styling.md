Selected timeline steps may be styled by altering colors or font size.
Use these properties in session step definition:

* `foreground` : [Color](#Color) - defines color of texts in the stimuli content.
  * default value: `"white"`
* `background` : [Color](#Color) - defines color of the stimuli background.
  * default value: `"black"`
* `fontSize` : number - size of the font in texts. 
  * default value: `24`
* `showCursor` : bool (nullable) - if set to `false` the cursor will be hidden. Steps that require user's interactions ignore this setting, e.g., [Questionary](Questionary-Step), [Eye Tracker Calibration](Eye-Tracker-Calibration-Step). If ommitted (or `null` value is passed), default settings for the step is used.

## Color 

Color is defined with an RGB string or with name. Supported formats:
* `#rgb`
* `#rrggbb`
* color name, e.g., `"Blue"`. See [Colors Class definition in MSDN](https://msdn.microsoft.com/en-us/library/system.windows.media.colors(v=vs.110).aspx) for complete list of available color names.


