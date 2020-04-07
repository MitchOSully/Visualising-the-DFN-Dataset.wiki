# Summary
This script should be attached to a GUI element, which we will denote as 'the element'. When the cursor hovers over the element, the user can no longer click on planets or meteoroids in the scene, rather, the clicks will only register on the GUI element. 

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`void OnPointerEnter(PointerEventData pointerEventData)`](#OnPointerEnter)  
[`void OnPointerExit(PointerEventData pointerEventData)`](#OnPointerExit)  

# Public Global Variables <a name = "publicglobalvariables">
### `ScreenMaster screenScript`
Reference to the screen script so we can alter `clickingActive`.

# [`void OnPointerEnter(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerEnter.html) <a name = "OnPointerEnter">
Sets `clickingActive` in [`ScreenMaster.cs`](ScreenMaster.cs) to false.

## Called When
The cursor first moves over the element.

# [`void OnPointerExit(PointerEventData pointerEventData)`](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Selectable.OnPointerExit.html) <a name = "OnPointerExit">
Sets `clickingActive` in [`ScreenMaster.cs`](ScreenMaster.cs) to true.

## Called When
The cursor first moves off the element.
