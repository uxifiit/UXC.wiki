Experiment session recording is open by supplying a JSON file with session definition. See User Manual - [Session Recording Definition](Session-Recording-Definition) and [Stimuli timeline steps definition](stimuli-timeline-definition) sections for reference. 

There are 3 ways how to open session recording in the UXC:

* [Locally defined session recording](#locally-defined-session-recording)
* [Remotely controlled session recording](#remotely-controlled-session-recording)
* [3rd party app controlled session recording](#3rd-party-app-controlled-session-recording)

In each case, a session definition JSON file must be supplied to instruct the UXC with:
* which devices to use for recording,
* timeline of stimuli for the participant. 

As an example of session, we define it with the following settings:

* Selected devices for recording: eye tracker, webcam, screencast, keyboard and mouse events.
* Welcome step - introduce participant to the experiment, request his or her name before start.
* Pre-session stimuli timeline (devices are not recording data):
    * Eye tracker calibration with default 9-point animation.
* Session stimuli timeline (data is recorded)
    * Instructions for eye tracker validation, 
    * Eye tracker data validation with default 9-point animation,
    * Instructions for the actual task in the experiment,
    * User interaction with an application, e.g., a webpage displayed in fullscreen,
    * Questionary.
* Post-session stimuli timeline (devices are not recording data): 
    * Thank the participant.

Corresponding JSON file for this session definition:

```javascript
{
    "project" : "Website usability study",
    "name" : "Pilot session",
    "devices" : [
        { "device": "ET" }, 
        { "device": "WCV" }, 
        { "device": "SC" },
        { "device": "KB" }, 
        { "device": "ME" }
    ],
    "welcome" : {
        "description" : [
            "In this experiment you will search a website for requested information.",
            "",
            "During the experiment, data of your eye movements, mouse movements, key presses,",
            "screencast and webcam video will be recorded for the research purposes.",
            "",
            "Experiment outline:",
            "1. Eye tracker setup - calibration & validation",
            "2. Experiment task",
            "3. Questionary"
        ],
        "id": "Participant",
        "questions": [
            {
                "actionType": "WriteAnswerQuestion",
                "id": "Name",
                "question": "Please, enter your name before starting the experiment.",
                "isRequired": true
            }
        ]
    },
    "preSessionSteps": [
        { 
            "action": { "actionType": "EyeTrackerCalibration" } 
        } 
    ],
    "sessionSteps": [
        {
            "action": { 
                "actionType": "Instructions",
                "instructions": [
                    "In the next screen you will be presented with similar point animation.",
                    "",
                    "Follow the moving point on the screen with your eyes.",
                    "",
                    "Start the animation by pressing the Continue button."
                ],
                "showContinue": true
            }
        },
        {
            "action": { "actionType": "EyeTrackerValidation" } 
        },
        {
            "action": {
                "actionType": "Instructions",
                "instructions": [
                    "Search the website of the UXIsk research group for the information page about their eye tracking group lab.",
                    "Study the webpage about the group lab.",
                    "",
                    "When you feel you have found all available information about the lab, press the F10 key.",
                    "",
                    "Open the web by pressing the Continue button."
                ],
                "showContinue": true
            }
        },
        { 
            "action": {
                "actionType": "LaunchProgram",
                "path": "c:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe",
                "arguments": "https://www.pewe.sk/uxi/ --kiosk"
            },
            "completion": { "hotkeys": [ "F10" ] } 
        },
        {
            "action": { 
                "actionType": "Questionary",
                "id": "Question",
                "questions": [
                    {
                        "actionType": "WriteAnswerQuestion",
                        "id": "WorkstationsCount",
                        "question": "How many workstations with an eye tracker are in the laboratory?",
                        "isRequired": true,
                        "validAnswerRegexPattern": "[0-9]+"
                    },
                    {
                        "actionType": "ChooseAnswerQuestion",
                        "id": "OtherSensorTypes",
                        "question": "What other sensor types are available in the laboratory?",
                        "limit": null,
                        "isRequired": true,
                        "answers": [
                            "EEG sensor",
                            "ECG sensor",
                            "GSR sensor",
                            "Webcam",
                            "Hand tracking"
                        ]
                    }
                ]
            }
        }
    ],
    "postSessionSteps": [
        {
            "action": {
                "actionType": "Instructions",
                "instructions": "Thank you for participating in the experiment." 
            },
            "completion": { "duration": "00:00:03" }
        }
    ]
}
```


## Locally defined session recording

<p><img src="https://github.com/uxifiit/UXC/blob/master/docs/usage/recording-local.png" alt="Overview of locally defined session recording" height="120" /></p>

Basic local session recording on a single workstation with the stimuli timeline:




* Open the Session Definition JSON file in the UXC app.

<p><img src="https://github.com/uxifiit/UXC/blob/master/docs/usage/recording-local-import.png" alt="Import Session Definition in the UXC" height="250" /></p>

* Invite participant to the experiment and start the recording - participants follow steps on the stimuli timeline. 
* Session recording data is stored locally in the app local data folder. 
* After the recording, take the session data for further analysis in your research. 


## Remotely controlled session recording

<p><img src="https://github.com/uxifiit/UXC/blob/master/docs/usage/recording-remote.png" alt="Overview of remotely controlled session recording" height="300" /></p>

Use UXR web application to sync session definitions on multiple workstations with the UXC client:

* Same as in the local recording, define stimuli timeline, perform pilot run of the study locally. 
* Share the session recording definition to the UXR group studies management application.
* Schedule session recording in the multiple eye trackers laboratory and invite participants for the expriment. 
* Launch UXC client application on the workstations in the laboratory.
* Session recording definition will be synced from the UXR and prepared for recording.
* Briefly describe experiment to the participants, during the recording they will be guided by your instructions on the timeline. 
* Start the session recording. 
* Experiment stimuli timeline will be played for each participant and they will complete the experiment.
* During the experiment, observe recording status of each participants in the dashboard in the UXR web application.
* When a participants completes the experiment, recording data is synchronized to the UXR web application.
* Download recording data of all participants and experiment sessions from the UXR web application for further analysis in your research. 


## 3rd party app controlled session recording

<p><img src="https://github.com/uxifiit/UXC/blob/master/docs/usage/recording-external.png" alt="Overview of 3rd party app controlled session recording" height="200" /></p>

A 3rd party application, e.g., a web application or desktop application may trigger session recording through the local API:

* Launch the UXC application and keep it running in background.
* Instruct the study participant to visit your website. 
* The website will connect to the UXC through the local API and will start the session recording. 

```
$ curl -X POST \ 
       -H 'Content-Type: application/json' \
       --data '{ /* Session Definition JSON */ }' \
       http://localhost:55555/api/session/recording/open
```

* Participant uses your application during the experiment which controls the session recording.
* After the recording, take the session data for further analysis in your research (may be uploaded to the UXR, if available, as well).

See [API Reference](API-Reference) section for details.
