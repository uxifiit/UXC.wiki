Session recording may be defined through the application user interface, or by supplying Session Definition JSON. This JSON definition can be imported using the UXC app UI, local REST API or synced from the UXR management application.

Each object property is specified in this format:


## Session Definition JSON Structure



Every session recording is defined with the session definition object. 

* `name` : string - name of the session recording. 
* `project` : string (optional) - name of the project which this session belongs to. This value is optional, if the session is not started locally.
* `devices` : [DeviceDefinition](#device-definition)[] - array of definitions for devices used in the recording.
* `welcome` : [WelcomeStep](#welcome-step) (optional) - definition of the first timeline step with introduction into the experiment.
* `preSessionSteps` : [TimelineStep](#timeline-steps)[] - array of stimuli which are executed in sequence *before* the recording with devices starts. No data is recorded with devices during this part of the session. 
    * **Example:** Eye tracker calibration must be done before the eye tracker starts recording data. Use [Eye Tracker Calibration](timeline-eye-tracker-calibration-step) step in this timeline. Other steps may be used as well, e.g., [Instructions](timeline-instructions-step) step, [Questionary](timeline-questionary-step) step, etc.
* `sessionSteps` : [TimelineStep](#timeline-steps)[] (optional) - the main stimuli timeline with steps executed during the recording. 
    * If ommitted or the array is empty, defaults to the single [Show Desktop](timeline-show-desktop-step) step.
    * **Note**, do not use [Eye Tracker Calibration](timeline-eye-tracker-calibration-step) step here, since the eye tracker will be recording data and will not be able to switch into calibration mode. Instead, use the [Eye Tracker Validation](timeline-eye-tracker-validation-step) step to display similar points sequence for eye tracking data validation.
* `postSessionSteps` : [TimelineStep](#timeline-steps)[] (optional) - last sequence of steps displayed after the main timeline is completed. No data is recorded with devices during this part of the session.
    * **Example**: show concluding [Instructions](timeline-instructions-step) to the participant, e.g., "Thanks for participating.", or give [Questionary](timeline-questionary-step), answers will be still saved to the session data.


## Device definition

Each device required for the session recording is specified with the typecode of the device and its optional configuration. Properties:

* `device` : string (enum) - device type code, one of the following values: 
    * `"ET"` - Eye tracker
    * `"EXTEV"` - External events
    * `"KB"` - Keyboard events
    * `"ME"` - Mouse events 
    * `"WCA"` - Webcam audio
    * `"WCV"` - Webcam video
    * `"SC"` - Screencast video
* `configuration` : object (optional) - configuration settings for the device. See description of each device for available settings, if any; otherwise ignore.


## Welcome step

Session recording may be started with introduction slide that contains description of the experiment, button to start the experiment, and optionally a questionary. Welcome step is the only step defined outside of the timeline in the session definition object. By default it displays name of the session and button to start. It may also contain instructions for the experiment and questionary. 

### Definition

* `ignore` : boolean - whether the welcome step should be displayed or ignored. 
* `customTitle` : string (optional) - title of the experiment displayed to the participant. If empty, session name from the session definition is used.
* `description` : string (optional) - instructions for experiment displayed to the participant.
* [Questionary](timeline-questionary-step) step properties (optional).

### Result

Successful if user started recording. See [Questionary step - Result](timeline-questionary-step) for additional values if the definition of welcome step contained questionary items. 


## Timeline steps

Each timeline step is defined with:

### Definition 

* `action` : `StepActionSettings` - each step type is defined with its name and settings.
    * `actionType : string` - name of the timeline step.
    * other settings specific to each timeline step.
* `completion` : `StepCompletionSettings` - how the current step can be completed:
    * `duration` : `TimeSpan` - timeout duration in `hh:mm:ss` format, e.g., for 10 minutes use `"00:10:00"`
    * `shortcuts` : `string[]` - array of keys enabled to complete the step, any of the following values:
        *  `Space, Enter, PageUp, PageDown, Left, Right, Up, Down, Tab, F1..F11`
    * default: no completion settings, participant must advance to next step using the client application UI. 

Execution of each step is recorded in the session recording data:

### Result 

* `step` - definition object of the executed step.
* `startedAt` : `DateTime` - local timestamp when the step execution started, i.e., when it was displayed to the participant.
* `result` - result of the executed step
    * `resultType` : `string` - how the step was completed, any of the following values: 
        * `Successful` - participant successfuly completed the step,
        * `Skipped` - step was skipped through the application UI,
        * `Failed` - step execution was interrupted, recording session was cancelled.
    * (optional) Result data specific to each timeline step, see *Result* section in definitions of each step if specified.

### Available step types

Currently, these steps are supported:

* [Eye Tracker Calibration](timeline-eye-tracker-calibration-step)
* [Eye Tracker Validation](timeline-eye-tracker-validation-step)
* [Instructions](timeline-instructions-step)
* [Questionary](timeline-questionary-step)
* [Show Desktop](timeline-show-desktop-step)
* [Launch Program](timeline-launch-program-step)
* [Fixation Filter](timeline-fixation-filter-step)


## Examples

Record eye tracking data, external events, keyboard events, mouse events, webcam and screencast video.
Start the session with introduction screen with custom description, then proceed with the eye tracker calibration. After the eye tracker is calibrated, start the recording. First, show the eye tracker validation, after which let user work applications on desktop. To stop the recording, press F10.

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
            "completion": { "shortcuts": [ "F10" ] } 
        }
    ],
    "welcome" : {
        "description" : "In this experiment you will read news websites."
    }
}
```
