# Summary
Executes the `start()` and `update()` functions in other programs in a desired order. 

# Public global variables
### `DateHelper helperScript`
### `BodyPlotter plotterScript`
### `ScreenMaster screenScript`
### `CameraController cameraScript`

These are all references to other scripts in the program.

# `void Start()`
Calls the `start()` functions of the 4 other scripts in the desired order.
Executed before frame 1 for setting up the game.
## Params
None
## Returns
None
## Calls
* `DateHelper.start()`
* `BodyPlotter.start()`
* `ScreenMaster.start()`
* `CameraController.start()`
## Called By
* **Unity System**

# `void Update()`
Calls the `update()` functions of 3 other scripts in the desired order.
Executed every frame.
## Params
None
## Returns
None
## Calls
* `BodyPlotter.update()`
* `ScreenMaster.update()`
* `CameraController.update()`
## Called By
* **Unity System**

# `public void quitGame()`
**GUI Method**
Quits the game.
## Params
None
## Returns 
None
## Calls
None
## Called By
* The 'X' button on in the lower-right corner of the screen.

