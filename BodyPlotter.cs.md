# Summary <a name="summary"/>
The backbone of the operation. It takes care of several important things:

* Reading data from CSV files.
* Calculating and assigning values to planets and meteoroids.
* Instantiating planets and meteoroids at beginning of game.
* Recalculating the positions of all bodies every frame.
* Updates the scene when the time is changed.
* Resizing halos and orbit lines according to camera distance every frame.
* Activates / Reactivates bodies and orbit lines when a button is pressed on the GUI system. This script should be assigned to an empty GameObject.

# List of Functions
[Public Global Variables](#publicglobalvariables)  
[Private Global Variables](#privateglobalvariables)

[`void start()`](#start)  
[`void update()`](#update)  
[`void makePlanets()`](#makePlanets)  
[`void makeMeteoroids()`](#makeMeteoroids)  
[`void updatePlanets()`](#updatePlanets)  
[`void updateMeteoroids()`](#updateMeteoroids)  
[`void createLine(GameObject body, string type)`](#createLine)  


# Public global variables <a name = "publicglobalvariables">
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
If `true`, calculates the orbit lines of all celestial bodies. If `false`, skips the calculation and inhibits the user from turning them on. Use this to speed the program up if the dataset is too large.  
Default is `true`.

### `double daysPerFrame = 1`
Determines the speed of the program; specifically, the number of days elapsing per frame.  
Default is 1.

### `bool paused = false`
Tells program if the game is in a paused state. The time and positions will be updated if paused is `false`, and will not be updated if it is `true`.  
Default is `false`.

### `bool movingCamera = false`
Tells program if user is currently moving the camera (dragging or scrolling).  
_Note: This can possibly be removed_

# Private global variables <a name = "privateglobalvariables">
### `GameObject[] planets, meteoroids`
Arrays of the planet and meteoroid GameObjects in the scene.

### `double totalDays`
The number of days that the program will run for.

### `List<Dictionary<string, object>>[] elLists`
An array of lists that will each be filled by the elements in the planet CSV files.  
Each array element is a List of lines in a planet CSV file.  
Each list entry is a Dictionary of elements in a line. The keys are the column names (specified in the first line of the file) and the entries are the values in that column on the given line.  
_Note: This may not need to be global_

# `void start()` <a name = "start">
Sets the global variable `totalDays`.  
Calls functions to create planets and meteoroids.

## Params 
None

## Returns 
None

## Calls
* `makePlanets()`
* `makeMeteoroids()`

## Called By
* `MasterScript.Start()`

# `void update()` <a name = "update">
Increments the `daysElapsed` variable.  
Calls functions to update planets and meteoroids.

## Params
None

## Returns 
None

## Calls
* `updatePlanets()`
* `updateMeteoroids()`

## Called By
* `MasterScript.Update()`

# `void makePlanets()` <a name = "makePlanets">
Reads the CSV planet files and assigns values to the planet scripts.

Instantiates all planets in their initial positions along with their orbital lines. 

## Params
None

## Returns
None

## Calls
* `createLine(GameObject body, string type)`
* `CSVReader.Read(string fileName)`
* `PlanetInfo.setConstants()`
* `PlanetInfo.getPositionAt(double JD)`
* `PlanetInfo.setInfoText()`

## Called by
* `start()`

# `void makeMeteoroids()` <a name = "makeMeteoroids">
Reads the CSV meteoroid file and assigns values to the meteoroid scripts.

Instantiates all meteoroids in their initial positions along with their orbital lines. 

## Params
None

## Returns
None

## Calls
* `createLine(GameObject body, string type)`
* `CSVReader.Read(string fileName)`
* `MeteoroidInfo.setM0(double vu0)`
* `MeteoroidInfo.setConstants()`
* `MeteoroidInfo.setInfoText()`
* `MeteoroidInfo.calculateCrashPosition(double vu0)`
* `MeteoroidInfo.getPositionAt(double JD)`

## Called By
* `start()`

# `void updatePlanets()`
Puts planets and their trails in the positions corresponding to the current day.

Also resizes the planets' lines and halos according to the camera distance.

## Params
None

## Returns
None

## Calls
* `PlanetInfo.getPositionAt(double JD)`
* `updateTrail(GameObject body, string type)`
* `resize(GameObject body, string type)`

## Called By 
* `update()`

# `void updateMeteoroids()`
Puts meteoroids and their trails in the positions corresponding to the current day. Also must check if the current day is past the meteoroid's crash date.

Also resizes lines and halos.

## Params
None

## Returns
None

## Calls
* `checkCollision(GameObject meteoroid)`
* `updateTrail(GameObject body, string type)`
* `resize(GameObject body, string type)`
* `MeteoroidInfo.getPositionAt(double JD)`

## Called By
* `update()`

# `void createLine(GameObject body, string type)`
In charge of calculating positions for the solid orbit line and the fade-away trail line of the imported body. It gives these positions to the solid orbit line (a child of the body) and the body's script.

## Params
| Name | Type | Description |
| --- | --- | --- |
| `body` | `GameObject` | Reference to the planet or meteoroid that we are assigning orbit lines to. |
| `type` | `string` | Tells us if it's a planet or meteoroid. We get the appropriate component and values based off this. |

## Returns 
None

## Calls
* `PlanetInfo.getPositionAt(double JD)`
* `MeteoroidInfo.getPositionAt(double JD)`

## Called By
* `makePlanets()`
* `makeMeteoroids()`

# `void updateTrail(GameObject body, string type)`

# `void checkCollision(GameObject meteoroid)`

# `void resize(GameObject body, string type)`

# `float getDistanceY(GameObject body)`

# `void skipToDay(float newJD)`

# `void pauseGame()`

# `void resumeGame()`

# `void changeYear(float newJD)`

# `void planetsON(bool isOn)`

# `void planetsOFF(bool isOn)`

# `void meteoroidsON(bool isOn)`

# `void meteoroidsOFF(bool isOn)`

# `void planetLinesFADE(bool isOn)`

# `void planetLinesSOLID(bool isOn)`

# `void planetLinesOFF(bool isOn)`

# `void meteoroidLinesSOLID(bool isOn)`

# `void meteoroidLinesOFF(bool isOn)`

# `void planetScaleAUTO(bool isOn)`

# `void planetScaleREAL(bool isOn)`

# `void planetScaleCUSTOM(float inScale)`

# `void sunScaleAUTO(bool isOn)`

# `void sunScaleREAL(bool isOn)`

# `void sunScaleCUSTOM(float inScale)`

# `void meteorScaleAUTO(bool isOn)`

# `void meteorScaleCUSTOM(float inScale)`

