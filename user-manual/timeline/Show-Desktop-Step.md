Displays desktop and allows participant interact with operating system or installed applications. 

To complete the step, use the StepCompletionSettings in [Timeline step definition](Session-Recording-Definition#Timeline-step-definition).
 
## Definition 

* `actionType : "ShowDesktop"` (required)
* `minimizeAll` : boolean - if set to `true`, all running applications are minimzed before showing the desktop to the participant. This setting does not apply to the UXC application window, which is hidden in tray during the recording by default. 

## Result 

* `resultType : "Successful"`

## Examples

Shows desktop without minimizing currently running applications. 

```javascript
{
    "actionType": "ShowDesktop",
    "minimizeAll": false
}
```

