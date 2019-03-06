**Code:** ME

Mouse events are recorded with the Windows API hook. 

## Recording data

Each mouse event represents *move*, button event, or wheel scroll.

* `Timestamp` : DateTime - Timestamp when the event was recorded.
* `EventType` : MouseEventType, one of the following values:
    + `"Move"`
    + `"Click"`
    + `"ButtonUp"`
    + `"ButtonDown"`
    + `"DoubleClick"`
    + `"Wheel"`
    + `"DragStart"`
    + `"DragFinish"`
* `Button` : MouseButton, one of the following values:
    + `"None"`
    + `"Left"`
    + `"Right"`
    + `"Middle"`
    + `"XButton1"`
    + `"XButton2"`
* `Delta` : int - vertical scroll change, if the wheel was moved.
* `X` : int - horizontal position of the cursor in pixels.
* `Y` : int - vertical position of the cursor in pixels

For reference, see [MouseEventData class definition](https://github.com/uxifiit/UXC/blob/master/src/core/UXC.Core.Data/Input/MouseEventData.cs) in the project's repository.

