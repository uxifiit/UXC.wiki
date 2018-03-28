Each session with eye tracker should start with the eye tracker calibration. Use this step in the *pre-session* timeline of the [Session Definition](Session-Recording-Definition).


## Definition 
<!--
* (optional) `plan` : `string` - name of the predefined calibration plan - one of the values `Basic9, Basic5, Diamond12`. See below for description.
    * Default `"Basic9"` is used if no `plan`, nor `customPlan`, is specified.
-->

* `actionType : "EyeTrackerCalibration"`
* `customPlan` : Point[] (optional) - custom sequence of calibration points. Each point is normalized value of the screen resolution, e.g., center point is `[ 0.5, 0.5 ]`. Specifying the custom plan overrides the default 9-point plan. Points may be defined in 2 ways, e.g, for *(0.4, 0.3)* point: 
    * As a tuple `[ 0.4, 0.3 ]`, or
    * As a Point object `{ x : 0.4, y : 0.3 }`

## Result

* `resultType` - `"Successful"`, if user completed the calibration; otherwise, `"Failed"`. 

No more data is stored here, calibration data is stored in the eye tracker device log file in the session recording data folder. 


## Calibration plan

For the eye tracker calibration, circle point is animated on the screen, following the calibration point sequence (plan), stopping at the point locations for a while when the tracker trains the eye model for that location on the screen. 

The default calibration plan is the 9-point plan. Custom plan may be speficied in the `customPlan` property:

```
[
    [ 0.1, 0.1 ], [ 0.1, 0.5 ], [ 0.1, 0.9 ], 
    [ 0.5, 0.1 ], [ 0.5, 0.5 ], [ 0.5, 0.9 ], 
    [ 0.9, 0.1 ], [ 0.9, 0.5 ], [ 0.9, 0.9 ]
]
```

This plan results in the following point animation, starting in the top left corner.

```
[*]      *       *
 |     / |     / |
 |    /  |    /  |
 *   /   *   /   *
 |  /    |  /    |
 | /     | /     |
 *       *       *
```

<!-- ### Plan5

```
[
    [ 0.1, 0.1 ],
    [ 0.5, 0.5 ],
    [ 0.9, 0.1 ],
    [ 0.9, 0.9 ],
    [ 0.1, 0.9 ]
]

[*]              *
   -           - |  
     -       -   | 
       - * -     |
                 |
                 |
 *---------------*
```

### Diamond12

```
[  
    [ 0.08, 0.08 ],
    [ 0.92, 0.08 ],
    [ 0.08, 0.92 ],
    [ 0.92, 0.92 ],

    [ 0.08, 0.5  ],
    [ 0.5 , 0.08 ],
    [ 0.92, 0.5  ],
    [ 0.5 , 0.92 ],

    [ 0.2 , 0.2 ],
    [ 0.8 , 0.8 ],
    [ 0.8 , 0.2 ],
    [ 0.2 , 0.8 ]
]

[*]------------- *                       *                         
               -                       -   -                        
            -                       -         -                     * -   - *
         -              =>       *--             *      =>           \ - -  | 
      -                               --      -                     * \     *
   -                                      --                           \
 * --------------*                       *    --[*]                    [*]          

``` -->