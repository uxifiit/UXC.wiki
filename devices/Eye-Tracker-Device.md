

## Recording Data 

### GazeData

Data structure containing raw gaze data from eye tracker.

* `trackerTicks` :  unsigned long number - Eye tracker timestamp ticks of the current sample.
* `validity` : [GazeDataValidity](#gazedatavalidity) - validity code of the eyes tracked by the tracker.
* `leftEye` : [EyeGazeData](#eyegazedata) - gaze data for the left eye.
* `rightEye` : [EyeGazeData](#eyegazedata) - gaze data for the right eye.
* `timestamp` : DateTime - local timestamp when the data was received from the eye tracker.

### EyeGazeData

Data structure describing one eye in GazeData object.
 
* `validity` : [EyeGazeDataValidity](#eyegazedatavalidity) - validity of this eye.
* `gazePoint2D` : Point2D - normalized 2D coordinates of the gaze on the screen.
* `gazePoint3D` : Point3D - eye gaze point on the calibration plane given in millimeters (User Coordinate System, see [Tobii Pro docs - Coordinate system](http://developer.tobiipro.com/commonconcepts/coordinatesystems.html)).
* `eyePosition3D` : Point3D - position of the eye in 3D space given in User Coordinate System.
* `eyePosition3DRelative`: Point3D - position of the eye in 3D space relative to the track box given in the Track Box Coordinate System (see [Tobii Pro docs - Coordinate system](http://developer.tobiipro.com/commonconcepts/coordinatesystems.html)).
* `pupilDiameter` : double - estimated diameter of the eye pupil in millimeters (see [Tobii Pro docs - Pupil diameter](http://developer.tobiipro.com/commonconcepts/pupildiameter.html)).


### GazeDataValidity

Enumerated value of valid eyes tracked by the eye tracker, see [Tobii Pro docs - Validity codes](http://developer.tobiipro.com/commonconcepts/validitycodes.html).
Only samples with value of `Both`, `Left` or `Right` should be used for data analysis. All possible values:

* `None`
* `Both`
* `Left`
* `Right`
* `ProbablyLeft`
* `UnknownWhichOne`
* `ProbablyRight`


### EyeGazeDataValidity

Enumerated value of single eye data validity. Only samples with value of `Valid` should be used for data analysis. [GazeDataValidity](#gazedatavalidity) value is combination of these validity codes for both eyes. All possible values:

* `Invalid`
* `Valid`
* `Probably`
* `Unknown`
