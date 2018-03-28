Display point sequence animation to focus participant's attention to predefined locations. The default 9-point plan consists of 9 combinations of `{ 0.1, 0.5, 0.9 }` values from the top left to the bottom right locations on the screen:

```
[ 0.1, 0.1 ], [ 0.1, 0.5 ], [ 0.1, 0.9 ], 
[ 0.5, 0.1 ], [ 0.5, 0.5 ], [ 0.5, 0.9 ], 
[ 0.9, 0.1 ], [ 0.9, 0.5 ], [ 0.9, 0.9 ]
```

This sequence results in the following sequence starting in the top left corner.

```
[*]      *       *
 |     / |     / |
 |    /  |    /  |
 *   /   *   /   *
 |  /    |  /    |
 | /     | /     |
 *       *       *
```

Any custom sequence may defined in the definition which will overwrite default 9-plan, together with duration of each animation step:


## Definition

* `actionType : "EyeTrackerValidation"`
* (optional) `points` : `Point[]` - custom point sequence, if null or empty, the default 9-plan is used. Points may be defined in 2 ways, e.g, for *(0.4, 0.3)* location: 
    * As a tuple `[ 0.4, 0.3 ]`
    * As a Point object `{ x : 0.4, y : 0.3 }`
* (optional) `pointDuration` : `TimeSpan` - how long the point stays on the location.
    * default: `00:00:02`
* (optional) `movementDuration` : `TimeSpan` - duration of the movement animation. 
* (optional) `instructionsDuration` : `string` - brief instructions displayed before the animation starts.
    * default: `"Follow the green point"`

## Result

Contains detailed information about point sequence animation.

* `resultType` - `Successful`, if the sequence completed; `Skipped`, if step timeout expired or hotkey was pressed; otherwise, `Failed`.  
* `points` : `PointDisplayTime[]` - array of objects with points and timestamps. Each object contains:
    * `point` : `Point2` - validation point location, as defined in the step definition.
    * `startTime` : `DateTime` - local timestamp when the point was displayed on the target location.
    * `endTime` : `DateTime` - local timestamp when the point started animating to other location.

