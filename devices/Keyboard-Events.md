**Code:** KB

Keyboard events are recorded using the Windows API hook. This data source should not be used if participants type their private information during the recording.

## Recording data

Each keyboard event may represent key *press*, pushing the key *down*, or releasing the key to go *up*. 

* `Timestamp` : DateTime - Timestamp when the event was recorded.
* `EventType` : KeyboardEventType - one of the following values:
    + `"KeyPress"`
    + `"KeyDown"`
    + `"KeyUp"`
* `Alt` : boolean - if <kbd>Alt</kbd> was held down during the event.
* `Control` : boolean - if <kbd>Ctrl</kbd> was held down during the event.
* `KeyCode` : Key 
* `KeyData` : Key
* `Modifiers` : Key
* `Shift` : boolean - if <kbd>Shift</kbd> was held down during the event.
* `KeyChar` : char

For reference, see [KeyboardEventData class definition](https://github.com/uxifiit/UXC/blob/master/src/core/UXC.Core.Data/Input/KeyboardEventData.cs) in the project's repository.
