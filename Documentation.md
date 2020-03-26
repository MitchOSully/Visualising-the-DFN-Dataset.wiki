# MasterScript.cs
Executes the `start()` and `update()` functions in other programs in a desired order. 

## Public global variables
### `DateHelper helperScript`
### `BodyPlotter plotterScript`
### `ScreenMaster screenScript`
### `CameraController cameraScript`

These are all references to other scripts in the program.

## `void Start()`
Calls the `start()` functions of the 4 other scripts in the desired order.
Executed before frame 1 for setting up the game.
### Params
None
### Returns
None

## `void Update()`
Calls the `update()` functions of 3 other scripts in the desired order.
Executed every frame.
### Params
None
### Returns
None

## `public void quitGame()`
Quits the game.
Called when the quit button on the screen is pressed.
### Params
None
### Returns 
None

# BodyPlotter.cs
## Public global variables
### `Datehelper helper`

Allows access to helper functions in DateHelper script.

### `ScreenMaster screenScript`

Must be given to planets to display info.

### `GameObject sun`

Reference to sun object (for scaling).

### `GameObject mercury, venus, earth, mars, jupiter, saturn, uranus, neptune`

Planet prefabs. Used to instantiate each planet.
### `GameObject meteoroidPrefab`

Meteoroid prefab. Used to instantiate every meteoroid.

### `string meteorFile`

The name of the CSV file to read (without the '.csv').

### `float plotScale`

The scale of the distances in the scene. One unit in plotScale equals one astronomical unit (AU).

### `bool showMeteorLines = true`

If `true`, calculates the solid orbit lines of all celestial bodies. If `false`, skips the calculation and inhibits the user from turning them on. Use this to speed the program up if the dataset is too large. 

Default is true

### `double daysPerFrame = 1`
Determines the speed of the program; specifically, the number of days elapsing per frame. 

Default is 1.

### `bool paused = false`

### `bool movingCamera = false`

## Private global variables
### `GameObject[] planets, meteoroids`

### `double totalDays`

### `List<Dictionary<string, object>>[] elLists`


