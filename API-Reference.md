UXC allows external application to control session recording, stimuli timeline, access gaze data during and after recording. UXC expose this functionality through REST services and websockets implemented with Microsoft SignalR. The local API are by default hosted on this endpoint:

```
http://localhost:55555/
```

Before calling the API, ensure:
* UXC has a reservation for the port in the firewall. See [Firewall Setup](Firewall-Setup) guide.
* REST services accepts and returns data in JSON format, use `content-type: application/json`in request header.
* If your web application is hosted on different domain, enable CORS for POST calls.
* If your web application is secured, enable HTTPS for UXC. See [Enabling HTTPS](Enabling-HTTPS-for-Localhost) guide. 

## REST API services 

* [Session Control](Session-Control-API)
    * [Get current recording details](Session-Control-API#get-current-recording-details)
    * [Get current recording status](Session-Control-API#get-current-recording-status)
    * [Get current recording identifier](Session-Control-API#get-current-recording-identifier)
    * [Start new recording](Session-Control-API#start-new-recording)
    * [Stop recording](Session-Control-API#stop-recording)
* [Stimuli Timeline Control](Stimuli-Timeline-Control-API)
    * [Continue to the next step](Stimuli-Timeline-Control-API#continue-to-next-step)
    * [Continue to new step](Stimuli-Timeline-Control-API#continue-to-new-step)
* [Session Settings](Session-Settings-API)
    * [Read setting](Session-Settings-API#read-setting)
    * [Write setting](Session-Settings-API#write-setting)
* [Recording Data Access](Recording-Data-Access-API)
    * [Get most recent gaze data](Recording-Data-Access-API#get-most-recent-gaze-data)
    <!-- 
    * [Read buffered gaze data](Recording-Data-Access-API#read-buffered-gaze-data)
    * [Download all raw gaze data](Recording-Data-Access-API#download-all-raw-gaze-data)
    * [Download all eye movement data](Recording-Data-Access-API#download-all-eye-movement-data) 
    -->
* [Devices](Devices-API)
    * [Get states of all devices](Devices-API#get-state-of-all-devices)
    * [Get state of a single device](Devices-API#get-state-of-a-single-device)
* [External Events Recording](External-Events-Recording-API)
    * [Send event](External-Events-Recording-API#Send-event)
    * [Send many events](External-Events-Recording-API#Send-many-events)


## SignalR hubs

TBA

## Entities

* [GazeData](API-Entities#GazeData)
* [EyeMovement](API-Entities#EyeMovement)


### REST Service definition template

Each REST API service is described with this template:

* Title
* HTTP Method, API route
* Description
* (optional) Request definition - parameters list and accepted request body for POST requests
* Reponse definition - response type and possible values
* Example CURL calls with sample responses 

## Session Definition used in API examples

For example CURL calls we use this sample session definition.

```javascript
{
    "project": "News reading experiment",
    "name": "Pilot session",
    "devices": [
        { "device": "ET" }, 
        { "device": "EXTEV" },
        { "device": "KB" }, 
        { "device": "ME" },
        { "device": "WCV" }, 
        { "device": "SC" }
    ],
    "welcome": {
        "description": "In this experiment you will read news articles.\nTry to identify public opinion about the recent events.",
        "id": "User",
        "questions": [
            {
                "actionType": "WriteQuestionAnswer",
                "id": "Name",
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
