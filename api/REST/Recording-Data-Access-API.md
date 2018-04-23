* [Get most recent gaze data](#get-most-recent-gaze-data)
<!--
* [Read buffered gaze data](#read-buffered-gaze-data)
* [Download all raw gaze data](#download-all-raw-gaze-data)
* [Download all eye movement data](#download-all-eye-movement-data) 
-->


## Get most recent gaze data

**GET** `/api/gaze`

Returns the most recent raw gaze data if the recording is running. Use this service for real-time gaze data access.

*Note:* due to response delay being higher than the eye tracker actual sampling frequency, this service is not recommended to be used for reading complete data recording.

### Request

* Parameters: None.
* Body: None.

### Response

[GazeData](API-Entities#GazeData) object.

### Examples 

```bash
$ curl -X GET http://localhost:55555/api/gaze

{"trackerTicks":1520490834855110,"validity":"Both","leftEye":{"validity":"Valid","gazePoint2D":{"x":0.54495026900463017,"y":0.587209920122632},"gazePoint3D":{"x":17.664712189497095,"y":140.27606983865189,"z":34.198004666362522},"eyePosition3D":{"x":-54.198213085827774,"y":40.887224934683445,"z":553.321295195394},"EyePosition3DRelative":{"x":0.65185659414328256,"y":0.3583069456794874,"z":0.34440429687492724},"pupilDiameter":5.9749908447265625},"rightEye":{"validity":"Valid","gazePoint2D":{"x":0.5325665049554118,"y":0.5608886453192099},"gazePoint3D":{"x":11.183396831597293,"y":148.37294932619511,"z":37.145031982054661},"eyePosition3D":{"x":8.4565180329127543,"y":38.68582073900734,"z":563.17174059984472},"eyePosition3DRelative":{"x":0.47177258798888033,"y":0.36884395622064403,"z":0.3772391764321128},"pupilDiameter":6.0805206298828125},"timeStamp":"2018-03-08T08:18:14.6157631+01:00"}
```

<!-- 

## Read buffered gaze data

* **GET** `/api/session/recording/buffer/recent/ET`
* **GET** `/api/session/recording/buffer/recent/ET?from={from}`
* **GET** `/api/session/recording/buffer/<sessionId>/ET`
* **GET** `/api/session/recording/buffer/<sessionId>/ET?from={from}`

For reading all raw gaze data during and after the recording, it is buffered into **1 second** chunks in real-time.
To read all data from the buffer, it is required to request newer chunks with the `from` parameter.

### Request

* `from` : DateTime string (optional) - use value from `timeStamp` of the previous chunk to get next chunk. If ommitted, the most recent first chunk is returned. 
* `sessionId` : string (optional) - session recording identifier. See [Session Control - Get current recording identifier](Session-Control-API#get-current-recording-identifier) for obtaining the identifier. For the most recent recording (currently running or completed), use `recent` value.



### Response
* GazeDataChunk object
  * `data` : [GazeData](API-Entities#GazeData)[] - array of raw gaze data contained in the chunk.
  * `timeStamp` : DateTime string - timestamp of the chunk, equals to timestamp of the last data in the array.

404 HTTP Status code is returned, if no recording is running or no chunk is available. Retry the request later.  

#### Try it 


## Download all raw gaze data


## Download all eye movement data 
-->