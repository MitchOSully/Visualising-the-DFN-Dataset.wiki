# Summary
Looks after everything to do with the GUI system on the screen, which mostly entails displaying or hiding GUI elements when the game is paused or a button is pressed.

In the Unity project, this script is added as a component to the screen canvas.

# List of Functions
[Public Global Variables](publicGlobalVariables)  
[Private Global Variables](privateGlobalVariables)

[`void start()`](start)  
[`void update()`](update)  
[`void pauseGame()`](pauseGame)  
[`void resumeGame()`](resumeGame)  
[`void hideControls()`](hideControls)  
[`void showControls()`](showControls)  
[`void controlTutorialPanel()`](controlTutorialPanel)  
[`void controlSettingsPanel()`](controlSettingsPanel)  
[`void displayInfoPanel(string title, string info, string citation)`](displayInfoPanel)  
[`void closeInfoPanel()`](closeInfoPanel)  
[`void changeSpeed(float inSliderValue)`](changeSpeed)  
[`void setUsingTimeSlider(bool inUsingTimeSlider)`](setUsingTimeSlider)  
[`void changeDateLive(string newDate)`](changeDateLive)  
[`void changeDateEnd(string newDate)`](changeDateEnd)  
[`void displayErrorMessage(string message)`](displayErrorMessage)  
[`void planetScaleAUTO(bool isOn)`](planetScaleAUTO)  
[`void planetScaleREAL(bool isOn)`](planetScaleREAL)  
[`void planetScaleCUSTOM(float inScale)`](planetScaleCUSTOM)  
[`void sunScaleAUTO(bool isOn)`](sunScaleAUTO)  
[`void sunScaleREAL(bool isOn)`](sunScaleREAL)  
[`void sunScaleCUSTOM(float inScale)`](sunScaleCUSTOM)  
[`void meteorScaleAUTO(bool isOn)`](meteorScaleAUTO)  
[`void meteorScaleCUSTOM(float inScale)`](meteorScaleCUSTOM)  

# Public Global Variables <a name = "publicGlobalVariables">
### `BodyPlotter plotterScript`

Reference to the `BodyPlotter.cs` script for checking `daysElapsed`, `paused` and other variables.

### `DateHelper helper` 

Reference to the `DateHelper.cs` script for displaying a JD (Julian Day) in the form dd/mm/yyyy.

### `CameraController cameraScript`

Reference to the `CameraController.cs` script for changing the camera pivots.

### `bool clickingActive` 

A Boolean that tells the `CameraController` script if the user's cursor is over a GUI element. If it is, then we must deactivate all dragging and scrolling capabilities that change the location of the camera.

***

The following variables are all references to GUI elements that we must activate/deactivate at certain times.

### `GameObject topLeftPanel`
This panel only contains the pivot menu.

### `GameObject pivotMenu`

### `GameObject topRightPanel`
This panel contains the date input-box, the speed slider and the small panel that displays the error messages

### `GameObject dateInput`

### `GameObject speedSlider`

### `GameObject errorMessagePrefab`

### `GameObject topCenterPanel`
This panel contains the pause and play buttons as well as the time slider.

### `GameObject pauseButton`

### `GameObject playButton`

### `GameObject timeSlider`

### `GameObject bottomRightPanel`
This panel contains the hide and show controls buttons, the tutorial button and panel, the settings button and panel and everything inside the settings panel.

### `GameObject hideButton`

### `GameObject showButton`

### `GameObject tutorialButton`

### `GameObject tutorialPanel`

### `GameObject settingsButton`

### `GameObject settingsPanel`
This panel is part of the bottom right panel. It contains the 'meteor lines' panel, 'meteor lines gone' panel, 'auto planet scale' toggle, 'real planet scale' toggle, planet scale slider, 'auto sun scale' toggle, 'real sun scale' toggle, sun scale slider, 'auto meteor scale' toggle and the meteor scale slider.

### `GameObject meteorLinesPanel`

### `GameObject meteorLinesGonePanel`

### `GameObject planetScaleAutoToggle`

### `GameObject planetScaleRealToggle`

### `GameObject planetScaleSlider`

### `GameObject sunScaleAutoToggle`

### `GameObject sunScaleRealToggle`

### `GameObject sunScaleSlider`

### `GameObject meteorScaleAutoToggle`

### `GameObject meteorScaleSlider`

### `GameObject infoPanel`
This panel is displayed when the user right-clicks on a planet or meteoroid. It shows information about that body. It contains the title, text (all the information), citation and the scrollbar.

### `GameObject infoPanelTitle`

### `GameObject infoPanelText`

### `GameObject infoPanelCitation`

### `GameObject infoPanelScrollbar`

# Private Global Variables <a name = "privateGlobalVariables">
### `bool usingTimeSlider = false`

Tells us if the time-slider (a GUI element that changes time) is being used. 

# `void start()` <a name = "start">

# `void update()` <a name = "update">

# `void pauseGame()` <a name = "pauseGame">

# `void resumeGame()` <a name = "resumeGame">

# `void hideControls()` <a name = "hideControls">

# `void showControls()` <a name = "showControls">

# `void controlTutorialPanel()` <a name = "controlTutorialPanel">

# `void controlSettingsPanel()` <a name = "controlSettingsPanel">

# `void displayInfoPanel(string title, string info, string citation)` <a name = "displayInfoPanel">

# `void closeInfoPanel()` <a name = "closeInfoPanel">

# `void changeSpeed(float inSliderValue)` <a name = "changeSpeed">

# `void setUsingTimeSlider(bool inUsingTimeSlider)` <a name = "setUsingTimeSlider">

# `void changeDateLive(string newDate)` <a name = "changeDateLive">

# `void changeDateEnd(string newDate)` <a name = "changeDateEnd">

# `void displayErrorMessage(string message)` <a name = "displayErrorMessage">

# `void planetScaleAUTO(bool isOn)` <a name = "planetScaleAUTO">

# `void planetScaleREAL(bool isOn)` <a name = "planetScaleREAL">

# `void planetScaleCUSTOM(float inScale)` <a name = "planetScaleCUSTOM">

# `void sunScaleAUTO(bool isOn)` <a name = "sunScaleAUTO">

# `void sunScaleREAL(bool isOn)` <a name = "sunScaleREAL">

# `void sunScaleCUSTOM(float inScale)` <a name = "sunScaleCUSTOM">

# `void meteorScaleAUTO(bool isOn)` <a name = "meteorScaleAUTO">

# `void meteorScaleCUSTOM(float inScale)` <a name = "meteorScaleCUSTOM">
