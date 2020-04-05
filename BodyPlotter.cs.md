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
[`void updateTrail(GameObject body, string type)`](#updateTrail)  
[`void checkCollision(GameObject meteoroid)`](#checkCollision)  
[`void resize(GameObject body, string type)`](#resize)  
[`float getDistanceY(GameObject body)`](#getDistanceY)  
[`void skipToDay(float newJD)`](#skipToDay)  

##### GUI Functions:
[`void pauseGame()`](#pauseGame)  
[`void resumeGame()`](#resumeGame)  
[`void changeYear(float newJD)`](#changeYear)  
[`void planetsON(bool isOn)`](#planetsON)  
[`void planetsOFF(bool isOn)`](#planetsOFF)  
[`void meteoroidsON(bool isOn)`](#meteoroidsON)  
[`void meteoroidsOFF(bool isOn)`](#meteoroidsOFF)  
[`void planetLinesFADE(bool isOn)`](#planetLinesFADE)  
[`void planetLinesSOLID(bool isOn)`](#planetLinesSOLID)  
[`void planetLinesOFF(bool isOn)`](#planetLinesOFF)  
[`void meteoroidLinesFADE(bool isOn)`](#meteoroidLinesFADE)  
[`void meteoroidLinesSOLID(bool isOn)`](#meteoroidLinesSOLID)  
[`void meteoroidLinesOFF(bool isOn)`](#meteoroidLinesOFF)  
[`void planetScaleAUTO(bool isOn)`](#planetScaleAUTO)  
[`void planetScaleREAL(bool isOn)`](#planetScaleREAL)  
[`void planetScaleCUSTOM(float inScale)`](#planetScaleCUSTOM)  
[`void sunScaleAUTO(bool isOn)`](#sunScaleAUTO)  
[`void sunScaleREAL(bool isOn)`](#sunScaleREAL)  
[`void sunScaleCUSTOM(float inScale)`](#sunScaleCUSTOM)  
[`void meteorScaleAUTO(bool isOn)`](#meteorScaleAUTO)  
[`void meteorScaleCUSTOM(float inScale)`](#meteorScaleCUSTOM)  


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
* [`makePlanets()`](#makePlanets)
* [`makeMeteoroids()`](#makeMeteoroids)

## Called By
* [`MasterScript.Start()`](MasterScript.cs#Start)

# `void update()` <a name = "update">
Increments the `daysElapsed` variable.  
Calls functions to update planets and meteoroids.

## Params
None

## Returns 
None

## Calls
* [`updatePlanets()`](#updatePlanets)
* [`updateMeteoroids()`](#updateMeteoroids)

## Called By
* [`MasterScript.Update()`](MasterScript.cs#Update)

# `void makePlanets()` <a name = "makePlanets">
Reads the CSV planet files and assigns values to the planet scripts.

Instantiates all planets in their initial positions along with their orbital lines. 

## Params
None

## Returns
None

## Calls
* [`CSVReader.Read(string fileName)`](CSVReader.cs#Read)
* [`PlanetInfo.setConstants()`](PlanetInfo.cs#setConstants)
* [`PlanetInfo.getPositionAt(double JD)`](PlanetInfo.cs#getPositionAt)
* [`createLine(GameObject body, string type)`](#createLine)
* [`PlanetInfo.setInfoText()`](PlanetInfo.cs#setInfoText)

## Called by
* [`start()`](#start)

# `void makeMeteoroids()` <a name = "makeMeteoroids">
Reads the CSV meteoroid file and assigns values to the meteoroid scripts.

Instantiates all meteoroids in their initial positions along with their orbital lines. 

## Params
None

## Returns
None

## Calls
* [`CSVReader.Read(string fileName)`](CSVReader.cs#Read)
* [`MeteoroidInfo.setM0(double vu0)`](MeteoroidInfo.cs#setM0)
* [`MeteoroidInfo.setConstants()`](MeteoroidInfo.cs#setConstants)
* [`MeteoroidInfo.setInfoText()`](MeteoroidInfo.cs#setInfoText)
* [`MeteoroidInfo.calculateCrashPosition(double vu0)`](MeteoroidInfo.cs#calculateCrashPosition)
* [`MeteoroidInfo.getPositionAt(double JD)`](MeteoroidInfo.cs#getPositionAt)
* [`createLine(GameObject body, string type)`](#createLine)

## Called By
* [`start()`](#start)

# `void updatePlanets()` <a name = "updatePlanets">
Puts planets and their trails in the positions corresponding to the current day.

Also resizes the planets' lines and halos according to the camera distance.

## Params
None

## Returns
None

## Calls
* [`PlanetInfo.getPositionAt(double JD)`](PlanetInfo.cs#getPositionAt)
* [`updateTrail(GameObject body, string type)`](#updateTrail)
* [`resize(GameObject body, string type)`](#resize)

## Called By 
* [`update()`](#update)

# `void updateMeteoroids()` <a name = "updateMeteoroids">
Puts meteoroids and their trails in the positions corresponding to the current day. Also must check if the current day is past the meteoroid's crash date.

Also resizes lines and halos.

## Params
None

## Returns
None

## Calls
* [`checkCollision(GameObject meteoroid)`](#checkCollision)
* [`MeteoroidInfo.getPositionAt(double JD)`](MeteoroidInfo.cs#getPositionAt)
* [`updateTrail(GameObject body, string type)`](#updateTrail)
* [`resize(GameObject body, string type)`](#resize)

## Called By
* [`update()`](#update)

# `void createLine(GameObject body, string type)` <a name = "createLine">
In charge of calculating positions for the solid orbit line and the fade-away trail line of the imported body. It gives these positions to the solid orbit line (a child of the body) and the body's script.

## Params
| Name | Type | Description |
| --- | --- | --- |
| `body` | `GameObject` | Reference to the planet or meteoroid that we are assigning orbit lines to. |
| `type` | `string` | Tells us if it's a planet or meteoroid. We get the appropriate component and values based off this. |

## Returns 
None

## Calls
* [`PlanetInfo.getPositionAt(double JD)`](PlanetInfo.cs#getPositionAt)
* [`MeteoroidInfo.getPositionAt(double JD)`](MeteoroidInfo.cs#getPositionAt)

## Called By
* [`makePlanets()`](#makePlanets)
* [`makeMeteoroids()`](#makeMeteoroids)

# `void updateTrail(GameObject body, string type)` <a name = "updateTrail">
Gives the newest positions to the trail of the imported body.

## Params
| Name | Type | Description |
| --- | --- | --- |
| `body` | `GameObject` | Reference to the planet or meteoroid that the orbit trail belongs to. |
| `type` | `string` | Tells us if it's a planet or meteoroid. We get the appropriate component based on this. |

## Returns 
None

## Calls
None 

## Called By 
* [`updatePlanets()`](#updatePlanets)
* [`updateMeteoroids()`](#updateMeteoroids)
* [`skipToDay(float newJD)`](#skipToDay)

# `void checkCollision(GameObject meteoroid)` <a name = "checkCollision">
Checks if the current time is past the imported meteoroid's crash date. If it is, then it sets the position of the meteoroid to its crash position, deactivates its trail and changes its colour to red. If it isn't, it reactivates the trail and sets the colour to white.

## Params
| Name | Type | Description |
| --- | --- | --- |
| `meteoroid` | `GameObject` | Reference to the meteoroid we're checking. |

## Returns
None

## Calls
None

## Called By 
* [`updateMeteoroids()`](#updateMeteoroids)
* [`skipToDay(float newJD)`](#skipToDay)

# `void resize(GameObject body, string type)` <a name = "resize">
Alters the size of the halo, sphere-collider and orbit line of the imported body according to its distance from the camera. 

Called every frame.

## Params
| Name | Type | Description |
| --- | --- | --- |
| `body` | `GameObject` | Reference to the planet or meteoroid that we are resizing. |
| `type` | `string` | Tells us if it's a planet or meteoroid. We get the appropriate component according to this. |

## Returns
None

## Calls
* [`getDistanceY(GameObject body)`](#getDistanceY)

## Called By
* [`updatePlanets()`](#updatePlanets)
* [`updateMeteoroids()`](#updateMeteoroids)

# `float getDistanceY(GameObject body)` <a name = "getDistanceY">
Calculates the y-component of the distance between camera and body. The y-direction is perpendicular to the solar system plane.

## Params
| Name | Type | Description |
| --- | --- | --- |
| `body` | `GameObject` | Reference to the body that we are calculating the distance to. |

## Returns
| Name | Type | Description |
| --- | --- | --- |
| `yDist` | `double` | The y-component of the distance between body and camera. |

## Calls
None

## Called By
* [`resize(GameObject body, string type)`](#resize)

# `void skipToDay(float newJD)` <a name = "skipToDay">
Moves all planets and meteoroids to their positions according to `newJD`. 

Called on the pause screen when the time is changed by a GUI element.

## Params
| Name | Type | Description | 
| --- | --- | --- | 
| `newJD` | `float` | The new date in Julian Days (JD) |

## Returns
None

## Calls
* [`PlanetInfo.getPositionAt(double JDay)`](PlanetInfo.cs#getPositionAt)
* [`updateTrail(GameObject body, string type)`](#updateTrail)
* [`checkCollision(GameObject meteoroid)`](#checkCollision)
* [`MeteoroidInfo.getPositionAt(double JDay)`](MeteoroidInfo.cs#getPositionAt)

## Called By
* [`changeYear(float newJD)`](#changeYear)

# `void pauseGame()` <a name = "pauseGame">
**GUI Method**

Sets the `paused` variable to true.

## Params
None

## Calls 
None

## Called By
* The pause button at the top-middle of the screen.

# `void resumeGame()` <a name = "resumeGame">
**GUI Method**

Sets the `paused` variable to false.

## Params
None

## Calls
None

## Called By
* The play button at the top-middle of the screen.

# `void changeYear(float newJD)` <a name = "changeYear">
**GUI Method**

If the game is paused, calls `skipToDay` with the new JD. 

## Params
| Name | Type | Description |
| --- | --- | --- |
| `newJD` | `float` | The new date in Julian Days. |

## Calls
* [`skipToDay(float newJD)`](#skipToDay)

## Called By
* The time-slider that spans the top of the screen.

# `void planetsON(bool isOn)` <a name = "planetsON">
**GUI Method**

Makes all the planet GameObjects active (visible).

## Called By
* The 'Planets On' toggle in the 'Settings' panel.

# `void planetsOFF(bool isOn)` <a name = "planetsOFF">
**GUI Method**

Makes all the planet GameObjects inactive (invisible).

## Called By
* The 'Planets Off' toggle in the 'Settings' panel.

# `void meteoroidsON(bool isOn)` <a name = "meteoroidsON">
**GUI Method**

Makes all the meteoroid GameObjects active.

## Called By
* The 'Meteoroids On' toggle in the 'Settings' panel.

# `void meteoroidsOFF(bool isOn)` <a name = "meteoroidsOFF">
**GUI Method**

Makes all the meteoroid GameObjects inactive.

## Called By
* The 'Meteoroids Off' toggle in the 'Settings' panel.

# `void planetLinesFADE(bool isOn)` <a name = "planetLinesFADE">
**GUI Method**

If toggle is being switched on, activates all planets' fade orbit lines. If being switched off, deactivates them.

## Called By
* The 'Planet Lines Fade' toggle in 'Settings' panel.

# `void planetLinesSOLID(bool isOn)` <a name = "planetLinesSOLID">
**GUI Method**

If toggle is being switched on, activates all planets' solid orbit lines. If being switched off, deactivates them.

## Called By
* The 'Planet Lines Solid' Toggle in 'Settings' panel.

# `void planetLinesOFF(bool isOn)` <a name = "planetLinesOFF">
**GUI Method**

Deactivates all planets' solid and fade orbit lines.

## Called By
* The 'Planet Lines Off' toggle in 'Settings' panel.

# `void meteoroidLinesFADE(bool isOn)` <a name = "meteoroidLinesFADE">

If toggle is being switched on, activates all meteoroids' fade orbit lines. If being switched off, deactivates them.

## Called By
* The 'Meteoroid Lines Fade' toggle in 'Settings' panel.

# `void meteoroidLinesSOLID(bool isOn)` <a name = "meteoroidLinesSOLID">
**GUI Method**

If toggle is being switched on, activates all meteoroids' solid orbit lines. If being switched off, deactivates them.

## Called By
* The 'Meteoroid Lines Solid' toggle in 'Settings' panel.

# `void meteoroidLinesOFF(bool isOn)` <a name = "meteoroidLinesOFF">
**GUI Method**

Deactivates all meteoroids' solid and fade orbit lines.

## Called By
* The 'Meteoroid Lines Off' toggle in 'Settings' panel.

# `void planetScaleAUTO(bool isOn)` <a name = "planetScaleAUTO">
**GUI Method**

Sets the sizes of all planets to a predetermined size that is visually appealing.

## Called By
* The 'Planet Scale Auto' toggle in 'Settings' panel.

# `void planetScaleREAL(bool isOn)` <a name = "planetScaleREAL">
**GUI Method**

Sets the sizes of all planets to a size that is accurate with respect to the distances between them (this renders them invisible since they are smaller than a single pixel).

## Called By
* The 'Planet Scale Real' toggle in 'Settings' panel.

# `void planetScaleCUSTOM(float inScale)` <a name = "planetScaleCUSTOM">
**GUI Method**

Sets the sizes of all planets to their AUTO sizes multiplied by `inScale`.

## Called By
* The slider bar under 'Planet Scale' in 'Settings' panel.

# `void sunScaleAUTO(bool isOn)` <a name = "sunScaleAUTO">
**GUI Method**

Sets the size of the sun to a predetermined size that is visually appealing.

## Called By
* The 'Sun Scale Auto' toggle in 'Settings' panel.

# `void sunScaleREAL(bool isOn)` <a name = "sunScaleREAL">
**GUI Method**

Sets the size of the sun to a size that is accurate with respect to the distances between bodies.

## Called By
* The 'Sun Scale Real' toggle in 'Settings' panel.

# `void sunScaleCUSTOM(float inScale)` <a name = "sunScaleCUSTOM">
**GUI Method**

Sets the size of the sun to its AUTO size multiplied by `inScale`.

## Called By
* The slider bar under 'Sun Scale' in 'Settings' panel.

# `void meteorScaleAUTO(bool isOn)` <a name = "meteorScaleAUTO">
**GUI Method**

Sets the sizes of all meteoroid halos to a predetermined size that is visually appealing.

## Called By
* The 'Meteoroid Scale Auto' toggle in 'Settings' panel.

# `void meteorScaleCUSTOM(float inScale)` <a name = "meteorScaleCUSTOM">
**GUI Method**

Sets the sizes of all meteoroid halos to the AUTO size multiplied by `inScale`.

## Called By
* The slider bar under 'Meteoroid Scale' in 'Settings' panel.

