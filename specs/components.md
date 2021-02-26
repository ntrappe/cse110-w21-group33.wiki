# Pomodoro Timer Web Component Structure

`Public Functions` should be implemented by using functions in the component.

`Custom Events` should be implemented by adding a custom event, and dispatching it when the specified item occurs.

## `<Timer/>`

### Component Content

 - Current Mode
 - Time Indicator
 - Start/Reset Button

### Public Functions

- `setTimer(min: number, mode: string)`
	 - Set the timer length and mode
	 - Should have no effect when timer is currently running
- `setProgress(progress: number)`
	 - Set the number of progress dots, between 0 and 4
- `setCalm(calm: boolean)`
	 - Determines if the seconds should be included in the tab
 
 ### Custom Events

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

### Component Content

 - Sliding Display
 - Input Fields for Various Settings

### Public Functions

- `enableSettings()`
	 - Allows all settings to be modified (used when timer is stopped)
- `disableSettings()`
	 - Prevents timer-related settings from being modified (used when timer is running)
- `loadSettings(calm: boolean, volume: number, sound: string, dark: boolean, work: number, shortBreak: number, longBreak: number)`
	 - Set all the current input values

 ### Custom Events

- `calmSet() -> calm: boolean`
	- Dispatched when calm setting is changed (true/false)
- `volumeSet() -> volume: number`
	- Dispatched when volume level is changed (0 to 100)
- `soundSet() -> sound: string`
	- Dispatched when sound selection is changed (sound name)
- `darkSet() -> dark: boolean`
        - Dispatched when dark mode is changed (true/false)
- `workSet() -> work: number`
	- Dispatched when work mode length is changed (1 to 59)
- `shortBreakSet() -> shortBreak: number`
	- Dispatched when short break mode length is changed (1 to 59)
- `longBreakSet() -> longBreak: number`
	- Dispatched when long break mode length is changed (1 to 59)
	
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