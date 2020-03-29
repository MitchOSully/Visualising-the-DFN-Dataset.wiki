# Summary
Stores information about a particular planet, most importantly its orbital elements. Also conducts calculations that convert orbital elements to a Cartesian (x,y,z) position.

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`void Start()`](#Start)  
[`void setConstants()`](#setConstants)  
[`Vector3 getPositionAt(double JDay)`](#getPositionAt)  
[`double calculateE(double e, double M)`](#calculateE)  
[`void setInfoText()`](#setInfoText)  
[`double toRadians(double degree)`](#toRadians)  
[`double toDegrees(double radian)`](#toDegrees)  

# Public Global Variables <a name = "publicglobalvariables">
### `double[] elements = new double[6]`

The planet's 6 orbital elements at J2000. 

### `double M0`

The planet's mean anomaly at J2000. 

### `double A, B, C, a, b, c`

Constants of a planetary orbit. Calculated from three of the orbital elements.

### `float plotScale`

The scale of the Unity scene (1 AU = ? metres). Need this for calculating worldspace positions.

### `float autoSize`

Default scale of this particular planet. 

### `float realSize`

Scale of this planet that agrees with the distances between the planets.

### `Vector3[] positions`

An array of every position this planet will every occupy for the duration of the game at one-day increments.

### `Material lineMaterial` 

Coloured material to give to the orbit lines.

### `int trailLength` 

Number of points in the planet's trail.

### `string infoText` 

A (very long) string that contains all information about this planet, to be displayed in the 'info panel' in [`ScreenMaster`](ScreenMaster.cs).

### `float radius`

For `infoText`. The radius of the planet in kilometres. 

### `float mass`

For `infoText`. The mass of the planet in kilograms.

### `float gravity`

For `infoText`. The strength of gravity on this planet in metres per second squared.

### `float period`

For `infoText`. The time it takes for this planet to complete one orbit around the sun (a year) in days.

# `void Start()` <a name = "Start">
One job: multiplies `autoSize` by 0.4. This decreases the planets' sizes by a respectable amount. 

## Params
None

## Returns
None

## Calls
None

## Called By
* **Unity System**

# `void setConstants()` <a name = "setConstants">
Initialises the constants `A`, `B`, `C`, `a`, `b` & `c`, which are characteristic of a planet's orbit shape. This is executed once before the program begins.

## Params
None (uses orbital elements in `elements`)

## Returns
None

## Calls
* [`toRadians(double degrees)`](#toRadians)

## Called By
* [`BodyPlotter.makePlanets()`](BodyPlotter.cs#makePlanets)

# `Vector3 getPositionAt(double JDay)` <a name = "getPositionAt">
Calculates the position of the planet at the imported Julian Day (JD) based on orbital elements and the constants `A`, `B`, `C`, `a`, `b` & `c`.

Method used is from _Astronomical Algorithms_ 2nd ed. by Jean Meeus (p227).

## Params 
| Name | Type | Description |
| --- | --- | --- |
| `JDay` | `double` | The date (in JD) that we must calculate the position at. |

## Returns
| Name | Type | Description | 
| --- | --- | --- |
| `position` | `Vector3` | The position of the planet in Cartesian (x,y,z) format. |

## Calls
* [`calculateE(double e, double M)`](#calculateE)
* [`toRadians(double degree)`](#toRadians)

## Called By
* [`BodyPlotter.makePlanets()`](BodyPlotter.cs#makePlanets)
* [`BodyPlotter.updatePlanets()`](BodyPlotter.cs#updatePlanets)
* [`BodyPlotter.createLine(GameObject body, string type)`](BodyPlotter.cs#createLine)
* [`BodyPlotter.skipToDay(double newJD)`](BodyPlotter.cs#skipToDay)

# `double calculateE(double e, double M)` <a name = "calculateE">
Calculates the eccentric anomaly (_E_) based on a planet's eccentricity (_e_) and mean anomaly (_M_).

## Params
| Name | Type | Description | 
| --- | --- | --- |
| `e` | `double` | Eccentricity (unitless). |
| `M` | `double` | Mean anomaly (degrees). |

## Returns
| Name | Type | Description |
| --- | --- | --- |
| `E` | `double` | Eccentric anomaly (degrees). |

## Calls
* [`toDegrees(double radian)`](#toDegrees)
* [`toRadians(double degree)`](#toRadians)

## Called By
* [`getPositionAt(double JDay)`](#getPositionAt)

# `void setInfoText()` <a name = "setInfoText">
Uses values already stored in the script to construct the `infoText` string. 

TO DO: include picture of a planet's info panel.

## Params
None

## Returns
None

## Calls
None

## Called By
* [`BodyPlotter.makePlanets()`](BodyPlotter.cs#makePlanets)

# `double toRadians(double degree)` <a name = "toRadians">
Converts an imported angle (degrees) to radians.

## Params
| Name | Type | Description | 
| --- | --- | --- |
| `degree` | `double` | Angle to convert (degrees). |

## Returns
| Name | Type | Description | 
| --- | --- | --- |
| NA | `double` | Converted angle (radians). |

## Calls
None

## Called By
* [`setConstants()`](#setConstants)
* [`getPositionAt(double JDay)`](#getPositionAt)
* [`calculateE(double e, double M)`](#calculateE)

# `double toDegrees(double radian)` <a name = "toDegrees">
Converts an imported angle (radians) to degrees.

## Params
| Name | Type | Description | 
| --- | --- | --- |
| `radian` | `double` | Angle to convert (radians). |

## Returns
| Name | Type | Description | 
| --- | --- | --- |
| NA | `double` | Converted angle (degrees). |

## Calls
None

## Called By
* [`calculateE(double e, double M)`](#calculateE)
