# Summary
This script should be attached to a GUI element that requires a dragging action (like sliders). We will denote the GUI element as 'the element'. When the cursor first clicks on the element, dragging is deactivated for the camera, so that when we move a slider we don't also move the camera. 

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`void OnPointeDown(PointerEventData pointerEventData)`](#OnPointerDown)  
[`void OnPointerUp(PointerEventData pointerEventData)`](#OnPointerUp)  

# Public Global Variables <a name = "publicglobalvariables">
### `CameraController cameraScript`
Reference to the camera script so we can alter `draggingActive`.

# [`void OnPointerDown(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerDown.html) <a name = "OnPointerDown">
Sets `draggingActive` in [`CameraController.cs`](CameraController.cs) to false.

## Called When
The mouse click button goes down over the element

# [`void OnPointerUp(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerUp.html) <a name = "OnPointerUp">
Sets `draggingActive` in [`CameraController.cs`](CameraController.cs) to true.

## Called When
The mouse click button is released from the element.
