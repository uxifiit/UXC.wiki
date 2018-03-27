Session recording may be defined through the application user interface, or by supplying Session Definition JSON. This JSON definition can be imported using the UXC app UI, local REST API or synced from the UXR management application.

Each object property is specified in this format:


## Session definition JSON structure



Every session recording is defined with the Session Definition object. 

* `name` : string - name of the session recording. 
* `project` : string (optional) - name of the project which this session belongs to.
* `devices` : [DeviceDefinition](#device-definition)[] - selection of devices for session recording.
* `welcome` : [WelcomeStep](welcome-step) (optional) - definition of the first timeline step with introduction into the experiment, may be omitted or ignored. Welcome step is a special [Timeline step](#timeline-step), see step details for options.
* `preSessionSteps` : [TimelineStep](#timeline-step)[] (optional) - array of stimuli which are executed in sequence *before* the recording with devices starts. No data is recorded during this part of the session. 
    * **Example:** Eye tracker calibration must be done before the eye tracker starts recording data. Use [Eye Tracker Calibration](timeline-eye-tracker-calibration-step) step in this timeline. Other steps may be used as well, e.g., [Instructions](timeline-instructions-step) step, [Questionary](timeline-questionary-step) step, etc.
* `sessionSteps` : [TimelineStep](#timeline-steps)[] (optional) - the main stimuli timeline with steps executed during the recording. 
    * If ommitted or the array is empty, defaults to the single [Show Desktop](timeline-show-desktop-step) step.
    * **Note**, do not use [Eye Tracker Calibration](timeline-eye-tracker-calibration-step) step here, since the eye tracker will be recording data and will not be able to switch into calibration mode. Instead, use the [Eye Tracker Validation](timeline-eye-tracker-validation-step) step to display similar points sequence for eye tracking data validation.
* `postSessionSteps` : [TimelineStep](#timeline-steps)[] (optional) - last sequence of steps displayed after the main timeline is completed. No data is recorded with devices during this part of the session.
    * **Example**: show concluding [Instructions](timeline-instructions-step) to the participant, e.g., "Thanks for participating.", or give [Questionary](timeline-questionary-step), answers will be still saved to the session data.


## Device definition

Each device required for the session recording is specified with the typecode of the device and its optional configuration. 

### Definition

* `device` : string (enum) - device type code, one of the following values: 
    * `"ET"` - [Eye tracker](Eye-Tracker-Device)
    * `"EXTEV"` - [External events](External-Events-Source)
    * `"KB"` - [Keyboard events](Keyboard-Events)
    * `"ME"` - [Mouse events](Mouse-Events)
    * `"WCA"` - [Webcam audio recording](Webcam-Audio-Recording)
    * `"WCV"` - [Webcam video recording](Webcam-Audio-Recording)
    * `"SC"` - [Screencast video recording](Screencast-Video-Recording)
* `configuration` : object (optional) - key-value configuration settings for the device. See description of each device for available settings, if any; otherwise ignore.

### Example

To select eye tracker, screencast video reocrding, and mouse events logging in session recording, set `devices` property to this array:

``` json
{
    // Session recording definition ...
    "devices": [ { "device": "ET" }, { "device": "SC" }, { "device": "ME" } ],
    // ...
}
```


## Timeline step

Each timeline step is defined with its action and completion settings. Step may be completed using the timeout duration, hotkey press, or on its own, e.g., participant clicks on button in the step to continue or confirms the eye tracker calibration. 

### Definition 

* `action` : StepActionSettings object - each step type is defined with its type name and settings:
  + `actionType` : string (required) - name of the timeline step.
  + other settings specific to each timeline step, see below.
* `completion` : StepCompletionSettings object (optional) - defines how the current step can be completed:
  + `duration` : TimeSpan (optional) - timeout duration in `hh:mm:ss` format, e.g., for 10 minutes use `"00:10:00"`
  + `hotkeys` : string[] (optional) - array of keys enabled to complete the step, any of the following values:
    + `Space, Enter, PageUp, PageDown, Left, Right, Up, Down, Tab, F1..F11`
  + default: no completion settings, participant must advance to next step using the client application UI. 

### Available step types

Currently, these steps are supported:

* [Eye Tracker Calibration](timeline-eye-tracker-calibration-step)
* [Eye Tracker Validation](timeline-eye-tracker-validation-step)
* [Instructions](timeline-instructions-step)
* [Questionary](timeline-questionary-step)
* [Show Desktop](timeline-show-desktop-step)
* [Launch Program](timeline-launch-program-step)
* [Fixation Filter](timeline-fixation-filter-step)

### Example

Show instructions to the participants for 30 seconds or until the F10 key is pressed:

```
{ 
    "action": {
        "actionType": "Instructions",
        "instructions": "Find and add green toy car to the shopping cart from the products list."
    },
    "completion": {
        "duration": "00:00:30",
        "hotkeys": [ "F10" ]
    }
}
```

See details of each step for more examples.

<!-- 
## Timeline step result

For every timeline step executed during the recording, result data are stored in the session recording data. In addition to common properties, each step may add its own specific properties to the result data object, see their description for more details.

### Definition

* `step` : [TimelineStep](#timeline-step) - original definition object of the executed step.
* `startedAt` : DateTime - local timestamp when the step execution started, i.e., when it was displayed to the participant.
* `result` - result of the executed step
    * `resultType` : `string` - how the step was completed, any of the following values: 
        * `Successful` - participant successfuly completed the step,
        * `Skipped` - step was skipped through the application UI,
        * `Failed` - step execution was interrupted, recording session was cancelled.
    * (optional) Result data specific to each timeline step, see *Result* section in definitions of each step if specified. -->



## Welcome step

At the start of the recording session, introduction step may be displayed informing the participant about the experiment. Session will start by clicking on the *Continue* button. Optionally, user may be prompted with set of questions to answer before the experiment can start. Welcome step is the only step defined outside of the timeline in the ession definition object. By default, it displays name of the session and button to start.

### Definition

* `ignore` : boolean - whether the welcome step should be displayed or ignored. 
* `customTitle` : string (optional) - title of the experiment displayed to the participant. If empty, session name from the session definition is used.
* `description` : string (optional) - instructions for experiment displayed to the participant.
* [Questionary](timeline-questionary-step) step properties (optional).

### Result

Successful if user started recording. See [Questionary step - Result](timeline-questionary-step) for additional values if the definition of welcome step contained questionary items. 



## Examples

Record eye tracking data, external events, keyboard events, mouse events, webcam and screencast video.
Start the session with introduction screen with custom description, then proceed with the eye tracker calibration. After the eye tracker is calibrated, start the recording. First, show the eye tracker validation, after which let the participant work interact with applications on desktop. To stop the recording, press F10.

```
{
    "project" : "News reading experiment",
    "name" : "Pilot session",
    "devices" : [
        { "device": "ET" }, 
        { "device": "EXTEV" },
        { "device": "KB" }, 
        { "device": "ME" },
        { "device": "WCV" }, 
        { "device": "SC" }
    ],
    "preSessionSteps": [
        { "action": { "actionType": "EyeTrackerCalibration" } } 
    ],
    "sessionSteps": [
        { "action": { "actionType": "EyeTrackerValidation" } },
        { 
            "action": { "actionType": "ShowDesktop", "minimizeAll": false }, 
            "completion": { "hotkeys": [ "F10" ] } 
        }
    ],
    "welcome" : {
        "description" : "In this experiment you will read news websites."
    }
}
```
