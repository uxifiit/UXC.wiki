Display textual instructions to the participant. Instructions are displayed at the center of the screen. This step may be completed using hotkey or timeout (from StepCompletionSettings object), or by showing *Continue* button in the bottom right corner of the screen, which the user may click on to advance to next step in the timeline.

## Definition

* `actionType : "Instructions"` (required)
* `instructions` : Text - text displayed in the center of the screen. This field can be either a single string value or array, which will be concanetad with new line character. 
* `showContinue` : boolean (optional) - specifies whether the *Continue* button should be displayed to allow participant to close instructions and advance to next step in the timeline.
   * default value: `false` - use [StepCompletionSettings](Stimuli-Timeline-Definition#timeline-step-definition) if default value is used, otherwise, the participant won't be able to continue.
* `continueButtonLabel` : string (optional) - text content of the continue button, default is `Continue`.

Instructions step can be styled with additional settings, see [Content Step styling](Content-Step-Styling) for more details.
* `foreground` : [Color](Content-Step-Styling#Color) (optional) - foreground color of the instructions text label.
  * default value: `"white"`
* `background` : [Color](Content-Step-Styling#Color) (optional) - background color.
  * default value: `"black"`
* `fontSize` : number
  * default value: `24`


## Result

* `resultType : "Successful"`

## Example

Show instructions for the next stimulus and *Continue* button to leave instructions. 

```javascript
{
    "action": {
        "actionType": "Instructions",
        "instructions": "Find a red circle in the mix of objects on the next slide.",
        "showContinue": true
    }
}
```

By default, style of instructions step may be altered, for example:
* Foreground (text) color: black
* Background color: white
* Font size: 30
* Hide mouse cursor

```javascript
{
    "action": {
        "actionType": "Instructions",
        "instructions": [
            "Find a red circle in mix of objects on the next slide.",
            "",
            "Press F10 to continue."
        ],
        "showContinue": false,
        "foreground": "black",
        "background": "white",
        "fontsize": 30,
        "showCursor": false
    },
    "completion": {
        "hotkeys": [ "F10" ]
    }
}
```
