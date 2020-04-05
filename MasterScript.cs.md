# Summary
Executes the `start()` and `update()` functions in other programs in a desired order. 

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`void Start()`](#start)  
[`void Update()`](#update)  
[`void quitGame()`](#quitGame)  
 
# Public global variables <a name = "publicglobalvariables">
### `DateHelper helperScript`
### `BodyPlotter plotterScript`
### `ScreenMaster screenScript`
### `CameraController cameraScript`

These are all references to other scripts in the program.

# `void Start()` <a name = "start">
Calls the `start()` functions of the 4 other scripts in the desired order.
Executed before frame 1 for setting up the game.
## Params
None
## Returns
None
## Calls
* [`DateHelper.start()`](DateHelper.cs#start)
* [`BodyPlotter.start()`](BodyPlotter.cs#start)
* [`ScreenMaster.start()`](ScreenMaster.cs#start)
* [`CameraController.start()`](CameraController.cs#start)
## Called By
* **Unity System**

# `void Update()` <a name = "update">
Calls the `update()` functions of 3 other scripts in the desired order.
Executed every frame.
## Params
None
## Returns
None
## Calls
* [`BodyPlotter.update()`](BodyPlotter.cs#update)
* [`ScreenMaster.update()`](ScreenMaster.cs#update)
* [`CameraController.update()`](CameraController.cs#update)
## Called By
* **Unity System**

# `void quitGame()` <a name = "quitGame">
**GUI Method**

Quits the game.
## Params
None
## Returns 
None
## Calls
None
## Called By
* The 'X' button in the lower-right corner of the screen.

