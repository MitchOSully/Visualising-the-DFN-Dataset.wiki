# Summary
This script should be attached to the time slider. It tells [`ScreenMaster.cs`](ScreenMaster.cs) when the time slider is being used and when it's not.

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`void OnPointeDown(PointerEventData pointerEventData)`](#OnPointerDown)  
[`void OnPointerUp(PointerEventData pointerEventData)`](#OnPointerUp)  

# Public Global Variables <a name = "publicglobalvariables">
### `CameraController cameraScript`
Reference to the camera script so we can call `setUsingTimeSlider()`.

# [`void OnPointerDown(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerDown.html) <a name = "OnPointerDown">
Sets `usingTimeSlider` in [`ScreenMaster.cs`](ScreenMaster.cs) to true.

## Calls
* [`ScreenMaster.setUsingTimeSlider(bool inUsingTimeSlider)`](ScreenMaster.cs#setUsingTimeSlider)

## Called When
The mouse click button goes down over the time slider.

# [`void OnPointerUp(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerUp.html) <a name = "OnPointerUp">
Sets `usingTimeSlider` in [`ScreenMaster.cs`](ScreenMaster.cs) to false.

## Calls
* [`ScreenMaster.setUsingTimeSlider(bool inUsingTimeSlider)`](ScreenMaster.cs#setUsingTimeSlider)

## Called When
The mouse click button is released from the time slider.
