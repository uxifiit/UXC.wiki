Session recording may be defined through the application user interface, or by supplying Session Definition JSON. This JSON definition can be imported using the UXC app UI, local REST API or retrieved from the UXR management application.

<p><img src="https://github.com/uxifiit/UXC/blob/master/docs/usage/sessions-ui.png" alt="Session Control UI" /></p>


## Session definition JSON structure

Every session recording is defined with the Session Definition object. 

* `name` : string - name of the session recording. 
* `project` : string (optional) - name of the project which this session belongs to.
* `devices` : [DeviceDefinition](#device-definition)[] - selection of devices for session recording.
* `welcome` : [WelcomeStep](Welcome-Step) (optional) - definition of the first timeline step with introduction into the experiment, may be omitted or ignored. Welcome step is a special [Timeline step](Stimuli-Timeline-Definition#timeline-step-definition), see step details for options.
* `preSessionSteps` : [TimelineStep](Stimuli-Timeline-Definition#timeline-step-definition)[] (optional) - array of stimuli which are executed in sequence *before* the recording with devices starts. No data is recorded during this part of the session. 
  + **Example:** Eye tracker calibration must be done before the eye tracker starts recording data. Use [Eye Tracker Calibration](Eye-Tracker-Calibration-Step) step in this timeline. Other steps may be used as well, e.g., [Instructions](Instructions-Step) step, [Questionary](Questionary-Step) step, etc.
* `sessionSteps` : [TimelineStep](Stimuli-Timeline-Definition#timeline-step-definition)[] (optional) - the main stimuli timeline with steps executed during the recording. 
  + If ommitted or the array is empty, defaults to the single [Show Desktop](Show-Desktop-Step) step.
  + **Note**, do not use [Eye Tracker Calibration](Eye-Tracker-Calibration-Step) step here, since the eye tracker will be recording data and will not be able to switch into calibration mode. Instead, use the [Eye Tracker Validation](Eye-Tracker-Validation-Step) step to display similar points sequence for eye tracking data validation.
* `postSessionSteps` : [TimelineStep](Stimuli-Timeline-Definition#timeline-step-definition)[] (optional) - last sequence of steps displayed after the main timeline is completed. No data is recorded with devices during this part of the session.
  + **Example**: show concluding [Instructions](Instructions-Step) to the participant, e.g., "Thanks for participating.", or give [Questionary](Questionary-Step), answers will be still saved to the session data.


## Device definition

Each device required for the session recording is specified with the typecode of the device and, optionally, its configuration. 

* `device` : string (enum) - device type code, one of the following values: 
    * `"ET"` - [Eye tracker](Eye-Tracker-Device)
    * `"EXTEV"` - [External events](External-Events-Source)
    * `"KB"` - [Keyboard events](Keyboard-Events)
    * `"ME"` - [Mouse events](Mouse-Events)
    * `"WCA"` - [Webcam audio recording](Webcam-Audio-Recording)
    * `"WCV"` - [Webcam video recording](Webcam-Audio-Recording)
    * `"SC"` - [Screencast video recording](Screencast-Video-Recording)
* `configuration` : object (optional) - key-value configuration settings for the device. See description of each device for available settings, if any; otherwise, ignore.


## Examples

Session definition template, fill-in comments with values and objects. 

```javascript
{
    "project": /* project name */,
    "name": /* session name */,
    "devices": [
         /* insert device definitions here */ 
    ],
    "welcome": /* welcome step definition */,
    "preSessionSteps": [
        /* insert session preparation steps */
        // { "action": { "actionType": "EyeTrackerCalibration" } },
    ],
    "sessionSteps": [
        /* insert session recording steps */
        // { "action": { "actionType": "ShowDesktop" }, "completion": { "hotkeys": [ "F10" ] } },
    ],
    "postSessionSteps": [
        /* insert session processing steps */
    ]
}
```

Example of a simple news articles reading experiment.

* Record eye tracking data, external events, keyboard events, mouse events, webcam and screencast video.
* Start the session with introduction screen with custom description, then proceed with the eye tracker calibration.
* After the eye tracker is calibrated, start the recording.
* First, show the eye tracker validation, after which let the participant interact with applications on desktop. To finish the experiment, press <kbd>F10</kbd>, which will complete the step of showing desktop. 
* After the recording, show message to the participant.
 

```javascript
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
    "welcome" : {
        "description" : "In this experiment you will read news articles."
    },
    "preSessionSteps": [
        { 
            "action": { "actionType": "EyeTrackerCalibration" } 
        } 
    ],
    "sessionSteps": [
        {
            "action": { "actionType": "EyeTrackerValidation" } 
        },
        { 
            "action": { "actionType": "ShowDesktop", "minimizeAll": false }, 
            "completion": { "hotkeys": [ "F10" ] } 
        }
    ],
    "postSessionSteps": [
        {
            "aciton": {
                "actionType": "Instructions",
                "instructions": "Thank you for participating in the experiment." 
            },
            "completion": { "duration": "00:00:10" }
        }
    ]
}
```


