# Summary
Controls the camera's position and orientation based on mouse input. Will also change the camera's pivot when the user makes a selection. 

In the Unity project, this script is assigned to the main camera.

# List of Functions
[Public Global Variables](#PublicGlobalVariables)  
[Private Global Variables](#PrivateGlobalVariables)

[`void start`](#start)  
[`void update`](#update)
[`void moveParent()`](#moveParent)
[`void updateLocalRotation()`](#updateLocalRotation)
[`void animateDrag()`](#animateDrag)
[`void updateCamDistance()`](#updateCamDistance)
[`void animateZoom()`](#animateZoom)
[`void changePivot(int selection)`](#changePivot)

# Public Global Variables <a name = "PublicGlobalVariables">
### `BodyPlotter plotterScript`

Reference to the BodyPlotter script for accessing the `movingCamera` variable.

### `GameObject pivot` 

Reference to the GameObject that the camera pivots around. Initially set to the sun.

### `float dragSensitivity = 4f`

The distance that the camera moves per drag increment. A larger number means a faster drag.

### `float dragSpeed = 10f`

The quickness of the drag animation. A large number means a quick animation (less smooth).

### `float scrollSensitivity = 2f`

The distance that the camera moves per scroll increment. A larger number means a faster zoom.

### `float scrollSpeed = 6f`

The quickness of the zoom animation. A large number means a quick animation (less smooth).

### `float moveSpeed = 10f`

The speed at which the camera moves to a new pivot.

### `bool draggingActive = true`

If true, camera-dragging works as normal. If false, the camera does not respond to dragging. It is only false when user is using a GUI element. Default is true.

### `bool scrollingActive = true`

If true, camera-zooming works as normal. If false, the camera does not respond to scrolling. It is only false when user is using a GUI element. Default is true.

# Private Global Variables <a name = "PrivateGlobalVariables">
### `Vector3 localRotation = (0, 0, 0)`

Current rotation of the camera (used for dragging).

### `float camDistance = 30f`

Current distance from camera to pivot (used to adjust scrolling). Default is 30 metres.

### `Vector3 offset`

Vector between camera and pivot at the start.

### `Transform cameraTransform`

The camera's 'transform' is a Unity component that encompasses its position and rotation. 

### `Transform parentTransform`

The transform of the camera's parent. The camera will follow its parent. This transform will be the pivot's transform.

# `void start()` <a name = "start">

# `void update()` <a name = "update">

# `void moveParent()` <a name = "moveParent">

# `void updateLocalRotation()` <a name = "updateLocalRotation">

# `void animateDrag()` <a name = "animateDrag">

# `void updateCamDistance()` <a name = "updateCamDistance">

# `void animateZoom()` <a name = "animateZoom">

# `void changePivot(int selection)` <a name = "changePivot">