# Pomodoro Timer Web Component Structure

`Methods / Inputs` should be implemented by using functions in the component.

`Events / Outputs` should be implemented by adding a custom event, and dispatching it when the specified item occurs.

## `<Timer/>`

### Contents

 - Mode
 - Time Indicator
 - Start/Reset Button

### Methods / Inputs

 - `setMode(min: number, mode: string)`
	 - Set the timer length and mode
	 - Should have no effect when timer is currently running
 - `setProgress(progress: number)`
	 - Set the number of progress dots, between 0 and 4
 - `stopTimer()`
	 - Stops the timer if it's running while the Finish button is pressed
 - `setResetButton()`
	- Sets button to 'Reset' when user clicks on 'Start'
 - `setStartButton()`
	- Sets button to 'Start' when user clicks on 'Reset' AND when timer hits 0:00
 - `display()`
	- Displays current time on screen
	- Dispatched when timer is reset or ticking
- `setTimer(min: number, mode: string)`
	 - Sets the number of minutes on the clock and which mode to display
- `setCalm(calm: boolean)`
	 - Determines if the seconds should be included in the tab
 
 ### Events / Outputs

- `timerStart()`
	- Dispatched when timer begins
- `timerFinish()`
	- Dispatched when timer hits 0:00
- `timerReset()`
	- Dispatched when timer is reset
- `tick() -> timeRemaining: number`
	- Routinely called under setInterval to decrement timer
	- Returns the number of seconds remaining



## `<Settings/>`

### Contents

 - Sliding Display
 - Various Settings

### Methods / Inputs

 - `enableSettings()`
	 - Allows settings to be opened (used when timer is stopped)
 - `disableSettings()`
	 - Prevents settings from being opened (used when timer is running)
 
 ### Events / Outputs

- `calmSet()`
	- Dispatched when calm setting is changed
- `volumeSet()`
	- Dispatched when volume level is changed
- `soundSet()`
	- Dispatched when sound selection is changed
- `muteSet()`
	- Dispatched when mute setting is changed
	
## `<Info/>`

### Contents

 - Informational Display

### Methods / Inputs

 - `enableInfo()`
	 - Allows info to be opened (used when timer is stopped)
 - `disableInfo()`
	 - Prevents info from being opened (used when timer is running)

## `<Finish/>`

### Contents

 - Modal Display
 - Statistics for the current day

### Methods / Inputs

- `showModal(pomodoroCount: number: shortCount: number, longCount: number, productiveTime: number, interruptedCount: number)`
	- Display modal with given statistics
	- Productive time is in minutes
	- Interrupted count only reflects interrupted Pomodoro sessions 
 
 ### Events / Outputs

- `modalRequest()`
	- Causes timer to stop if it's currently in progress

## `Control`

### Contents

 - Counters for pomos completed for long break, pomos completed in total
 - Loads settings from storage and updates settings component accordingly

### Functions

- `onLoad() // Whatever method is called when page loads`
	- `Timer.setMode("Pomodoro", 25, 0);`
- `Timer.addEventListener("timerStart")`
	- `Info.disableInfo();`
	- `Settings.disableSettings();`
- `Timer.addEventListener("timerFinish")`
	- `// Update counters`
	- `Timer.setMode("Short Break", 5, 0);`
	- `Info.enableInfo();`
	- `Settings.enableSettings();`
- `Timer.addEventListener("timerReset")`
	- `Info.enableInfo();`
	- `Settings.enableSettings();`
- `Modal.addEventListener("modalRequest")`
	- `Info.enableInfo();`
	- `Settings.enableSettings();`
	- `Timer.stopTimer();`
	- `Modal.showModal();`

## `Storage`

### Contents

 - Acts as interface for localStorage

### Methods / Inputs

- TBD
 
 ### Events / Outputs

- TBD

## `Tab`

### Contents

 - Displays information about the mode and the time remaining

### Methods / Inputs

- `setCalm(calm: boolean)`
	 - Determines if the seconds should be included in the tab
 
 ### Events / Outputs

- TBD

## `Sound`

### Contents

 - Plays sounds when a time session is complete

### Methods / Inputs

- `enableSound(enabled: boolean)`
	 - Determines if the sound should be played
- `playSound()`
	 - The sound should be played if sound is currently enabled
- `setSound(sound: string)`
	 - Set the location of the sound to be played

 
 ### Events / Outputs

- None