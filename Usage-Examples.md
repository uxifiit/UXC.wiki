UXC is designed to give us more freedom in conducting user studies both in multiple eye trackers laboratory and individually on a single computer. Here, we give example for the main 3 types of experiment session recording.

Experiment session recording can be defined through the UXC application interface or by supplying Session Definition JSON file. See User Manual - [Session Recording Definition](Session-Recording-Definition) and [Stimuli timeline steps definition](stimuli-timeline-definition) sections for reference. 

* [Locally defined session recording](#locally-defined-session-recording)
* [Remotely controlled session recording](#remotely-controlled-session-recording)
* [3rd party app controlled session recording](#3rd-party-app-controlled-session-recording)

## Locally defined session recording

<p><img src="https://github.com/uxifiit/UXC/blob/master/docs/usage/recording-local.png" alt="Overview of locally defined session recording" height="120" /></p>

Basic local session recording on a single workstation with the stimuli timeline:

* Define session recording in a JSON file with a stimuli timeline, for example:
    * Experiment introduction instructions,
    * Eye tracker calibration, 
    * Eye tracker data validation,
    * Instructions, 
    * User interaction with an application, e.g., a non-scrollable webpage displayed in fullscreen,
    * Questionary.
* Select devices for recording: eye tracker, webcam, screencast, keyboard and mouse events.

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
        "description" : "In this experiment you will read news articles.\nTry to identify public opinion about the recent events."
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
            "action": {
                "actionType": "LaunchProgram",
                "path": "c:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe",
                "arguments": "https://www.google.com/ --kiosk",
            },
            "completion": { "hotkeys": [ "F10" ] } 
        },
        {
            "action": { 
                "actionType": "Questionary",
                "questions": [
                    {
                        "actionType": "WriteQuestionAnswer",
                        "question": "What is the public opinion about the recent events?",
                        "isRequired": true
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
            "completion": { "duration": "00:00:10" }
        }
    ]
}
```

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
