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

* [Session Control](Session-Control)
    * [Get current recording details](Session-Control#get-current-recording)
    * [Get current recording status](Session-Control#get-current-recording-status)
    * [Get current recording identifier](Session-Control#get-current-recording-id)
    * [Start new recording](Session-Control#start-new-recording)
    * [Stop recording](Session-Control#stop-recording)
* [Stimuli Timeline Control](#timeline)
    * [Continue to the next step]()
    * [Continue to new step]()
* [Session Settins Access]
    * [Read setting]
    * [Write setting]
* [Recording Data Access](#data)
    * [Get most recent gaze data](#data-recent)
    * [Read buffered gaze data](#data-buffer)
    * [Download all raw gaze data](#data-gaze)
    * [Download all eye movement data](#data-movement)
* [Devices](#devices)
    * [Get state](#devices-state)


## SignalR methods

## Entities

* [Classes](#classes)
    * [GazeData](#classes-gaze)
    * [EyeMovement](#classes-movement)


### REST Service definition template

Each REST API service is described with this template:

```
# Title

**<HTTP METHOD>** <ROUTE>

<Description>

(## Parameters
<List of parameters in ROUTE>
)? 

(## Request
<Accepted request body for POST requests>
)?

## Response
* <Response type and possible values.>

## Examples
<Examples with curl, request and response samples>
```

## Session Definition used in API examples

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
