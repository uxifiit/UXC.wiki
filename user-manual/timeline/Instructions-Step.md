## Definition

* `actionType : "Instructions"` (required)
* `instructions` : string - text displayed in the center of the screen.
* `showContinue` : boolean (optional) - specifies whether the *Continue* button should be displayed to allow participant to close instructions and advance to next step in the timeline.
   * default value: `false` - use [StepCompletionSettings](Stimuli-Timeline-Definition#timeline-step-definition) if default value is used, otherwise, the participant won't be able to continue.

Instructions step is a Content Step, see [Content Step styling](Content-Step-Styling) for more details about styling. 

Instructions step can be styled with these additional settings, see [Content Step styling](Content-Step-Styling) for more details.
* `foreground` : [Color](Content-Step-Styling#Color) (optional) - foreground color of the instructions text label.
  * default value: `"white"`
* `background` : [Color](Content-Step-Styling#Color) (optional) - background color.
  * default value: `"black"`
* `fontSize` : number
  * default value: `24`


## Result

* `resultType : "Successful"`
