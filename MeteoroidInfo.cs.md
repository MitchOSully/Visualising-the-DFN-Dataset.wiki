# Summary
Stores information about a particular meteoroid, most importantly its orbital elements. Also conducts calculations that convert orbital elements to a Cartesian (x,y,z) position.

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`void setConstants()`](#setConstants)  
[`void setM0(double nu)`](#setM0)  
[`void calculateCrashPosition(double nu)`](#calculateCrashPosition)  
[`Vector3 getPositionAt(double JDay)`](#getPositionAt)  
[`double calculateE(double e, double M)`](#calculateE)  
[`string setInfoText()`](#setInfoText1)  
[`void setInfoText(string inInfoText)`](#setInfoText2)  
[`double toRadians(double degree)`](#toRadians)  
[`double toDegrees(double radian)`](#toDegrees)  

# Public Global Variables <a name = "publicglobalvariables">
### `DateHelper helper`

Reference to [`DateHelper`](DateHelper.cs) script for help with the conversion of Julian Day (JD) to Gregorian Date in [`setInfoText()`](#setInfoText)

### `double[] elements = new double[6]`

The meteoroid's 6 orbital elements at time of detection/crash. 

### `double M0`

The meteoroid's mean anomaly at time of detection/crash (degrees).

### `double nu0`

The meteoroid's true anomaly at time of detection/crash (degrees).

### `double A, B, C, a, b, c`

Constants of a meteoroid's orbit. Calculated from three of the orbital elements.

### `float plotScale`

The scale of the Unity scene (1 AU = ? metres). Need this for calculating worldspace positions.

### `double dayDetected` 

The JD of the meteoroid's impact with Earth.

### `bool landed`

Tells program if meteoroid has landed or not (utilised in [`BodyPlotter`](BodyPlotter.cs)).

### `Vector3 crashPosition`

The Cartesian coordinates of the meteoroid's crash.

### `Vector3[] positions`

An array of every position this meteoroid will every occupy for the duration of the game at one-day increments.

### `Material lineMaterial` 

Coloured material to give to the orbit lines.

### `int trailLength` 

Number of points in the meteoroid's trail.

### `string infoText` 

A (very long) string that contains all information about this meteoroid, to be displayed in the 'info panel' in [`ScreenMaster`](ScreenMaster.cs).

### `float period`

For `infoText`. The time it takes for this meteoroid to complete one orbit around the sun in days.

### `float burnDuration`

For `infoText`. The time in seconds that the meteor was visible in the atmosphere.

### `float mass`

For `infoText`. The mass of the meteoroid in kilograms.

### `float massError`

For `infoText`. The uncertainty in the meteoroid's mass (kilograms).

### `float numDataPts`

The number of data points that the DFN have on the path of this meteoroid.

### `float numCameras`

The number of DFN cameras that recorded this meteoroid's path through the atmosphere.

# `void setConstants()` <a name = "setConstants">

# `void setM0(double nu)` <a name = "setM0">

# `void calculateCrashPosition(double nu)` <a name = "calculateCrashPosition">

# `Vector3 getPositionAt(double JDay)` <a name = "getPositionAt">

# `double calculateE(double e, double M)` <a name = "calculateE">

# `string setInfoText()` <a name = "setInfoText1">

# `void setInfoText(string inInfoText)` <a name = "setInfoText2">

# `double toRadians(double degree)` <a name = "toRadians">

# `double toDegrees(double radian)` <a name = "toDegrees">

