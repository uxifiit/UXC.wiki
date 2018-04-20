Following possible data sources are supported in UXC:
* Tobii Pro eye trackers - using the [Tobii Pro SDK](http://developer.tobiipro.com/) - Tobii X2-60 and TX300 were tested,
* Webcam video and audio recording - using the [FFmpeg](https://www.ffmpeg.org/) binary,
* Screencast video recording - using the [UScreenCapture](http://www.umediaserver.net/umediaserver/download.html) utility and FFmpeg binary,
* Keyboard and mouse events logging - using the Windows API hooks,
* External events logging - using the locally hosted REST API and websockets with [ASP.NET SignalR](https://www.asp.net/signalr).

## Recording data



## Device states

Disconnected
Connected
Recording, implies Connected
Error


## Configuration

Each device may support configuration from two sources:
* App configuration - configured in the configuration files in the application installation folder.
* Session configuration - configured in the session definition, specific for each session recording.

```javascript
{
    "project": /* project name */,
    "name": /* session name */,
    "devices": [
        {
            "device" : "WCV",
            "configuration": { "preset" : "HD" }
        } 
    ],
    // ... other SessionDefinition settings
}
```


## Automatic control of devices
