# Summary
This script should be attached to a GUI element that requires a scrolling action (e.g. the Info Panel). We will denote the GUI element as 'the element'. When the cursor hovers over the element, zooming is deactivated for the camera, so that when we scroll in the element we don't also move the camera. 

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`void OnPointerEnter(PointerEventData pointerEventData)`](#OnPointerEnter)  
[`void OnPointerExit(PointerEventData pointerEventData)`](#OnPointerExit)  

# Public Global Variables <a name = "publicglobalvariables">
### `CameraController cameraScript`
Reference to the camera script so we can alter `zoomingActive`.

# [`void OnPointerEnter(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerEnter.html) <a name = "OnPointerEnter">
Sets `zoomingActive` in [`CameraController.cs`](CameraController.cs) to false.

## Called When
The cursor first moves over the element.

# [`void OnPointerExit(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerExit.html) <a name = "OnPointerExit">
Sets `zoomingActive` in [`CameraController.cs`](CameraController.cs) to true.

## Called When
The cursor first moves off the element.
