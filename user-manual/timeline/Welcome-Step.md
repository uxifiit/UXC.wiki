At the start of the recording session, welcome step may be displayed to describe the experiment to the participant. Session will start by clicking on the *Continue* button. Optionally, user may be prompted with set of questions to answer before the experiment can start. Welcome step is the only step defined outside of the timeline in the ession definition object. By default, it displays name of the session and button to start. `actionType` field is not required for this step.

## Definition

* `ignore` : boolean - whether the welcome step should be displayed or ignored. 
* `customTitle` : string (optional) - title of the experiment displayed to the participant. If empty, session name from the session definition is used.
* `description` : string (optional) - instructions for experiment displayed to the participant. Use `\n` to insert line breaks in the descriptions.
* [Questionary](questionary-step#definition) step properties (optional).

Welcome step can be styled with these additional settings, see [Content Step styling](Content-Step-Styling) for more details.
* `foreground` : [Color](Content-Step-Styling#Color) (optional) - text foreground color.
  * default value: `"white"`
* `background` : [Color](Content-Step-Styling#Color) (optional) - background color.
  * default value: `"black"`
* `fontSize` : number
  * default value: `24`

## Result

* `resultType` - `"Successful"` if the participant started recording; otherwise, `"Failed"`.
* Additional result values for questionary, if was included. See [Questionary step - Result](questionary-step#result) for details. 


## Examples

Example definition of the Welcome step with:
* Custom title.
* Description of the experiment. 

```javascript
{
    "customTitle": "Welcome",
    "description": "In this experiment you will read news articles.\nTo continue to next steps, use F10 key."
}
```

Example definition with changed colors of background to white and foreground to black. 

```javascript
{
    "customTitle": "Welcome",
    "description": "In this experiment you will read news articles.\nTo continue to next steps, use F10 key.",
    "foreground": "Black",
    "background": "White"
}
```

Example definition with all settings:
* Custom title and description.
* Questionary with text input for user name and terms acceptance for data recording. `id` properties (optional) identify questionary and individual questions. See [Questionary](questionary-step#definition) definition for details. 
* Changed colors in style.

```javascript
{
    "customTitle": "Welcome",
    "description": [
        "In this experiment you will read news articles.",
        "Enter your name before starting the experiment."
    ],
    "foreground": "Black",
    "background": "White"
    "id": "User",   
    "questions": [
        {
            "actionType": "WriteAnswerQuestion",
            "id": "Name",
            "question": "Your name",
            "isRequired": true
        },
        {
            "actionType": "ChooseAnswerQuestion",
            "id": "Terms",
            "question": "Data collection agreement",
            "isRequired": true,
            "answers": [ "I agree with data collection." ]
        }
    ]
}
```


## Usage in Session Definition

Welcome step is set in the `welcome` property of the [Session Definition](Session-Recording-Definition#session-definition-JSON-structure):

```javascript
{ // SessionDefinition 
    "welcome": /* insert Welcome Step definition object here */,
    // ...other SessionDefinition properties...
}
```

Ignore Welcome step in the session recording by setting the `ignore` property to `true`.

```javascript
{ // SessionDefinition
    "welcome" : { "ignore" : true },
    // ...other SessionDefinition properties...
}
```