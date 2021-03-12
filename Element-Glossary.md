## Element Glossary
**Note**: Make sure all IDs are unique. For example: `timer-button` instead of `button`.

### `<pomo-timer>`
- `link`: sets the styling for the component via an external CSS file
  - **id**: `timer-styles`
- `mode`: text above timer that displays current mode (e.g. 'Work')
  - **id**: `timer-mode`
  - **class**:`break` for short/long break styling, `work` for work styling
  - **data-mode**: `light-mode` or `dark-mode`
- `progressContainer`: holds the container for the 4 squares & space (use this to set dark/light)
  - **id**: `timer-progress-container`
  - **data-mode**: `light-mode` or `dark-mode`
- `progressTopSection`: container for 4 squares and spaces for pomo progress
  - **id**: `progress-top-section`
  - **class**: `progress-top-section`
- `square`: individual square object (there are 4, each individually referenced by a number)
  - **id**: `square#` where # represents a number between 1 and 4 (e.g. `square1`)
  - **class**: `square-on` makes it green, `square-off` makes it dark
- `timerText`: text for timer (main part of screen)
  - **id**: `timer-text`
  - **class**: `time`
  - **data-mode**: `light-mode` or `dark-mode`
- `timerButton`: toggle button for 'Start' or 'Reset' for the timer
  - **id**: `timer-button`
  - **data-mode**: `light-mode` or `dark-mode`

---

### `<pomo-tab>`
- `title`: text for tab (via title element)
  - **id**: `tab`

---

### `<pomo-settings>`
- `settingsModal`: Lightbox background
  - **id**: `settings-modal`
- `styles`: Link to external CSS for styles for settings
  - **id**: `settings-style`
- `sideBar`: Container that is the settings panel
  - **id**: `settings`
- `openButton`: Settings open button
  - **id**: `open-button`
- `closeButton`: Settings close button
  - **id**: `close-button`
- `workNumber`: Number input for work length
  - **id**: `work-number`
- `shortBreakNumber`: Number input for shortBreak length
  - **id**: `short-break-number`
- `longBreakNumber`: Number input for longBreak length
  - **id**: `long-break-number`
- `volumeSlide`: Range input for volume
  - **id**: `volume-slide`
- `volumeNumber`: Number input for volume
  - **id**: `volume-number`
- `soundSelect`: Select input for sound option
  - **id**: `sound-select`
- `calmSwitch`: Toggle Switch for calm mode
  - **id**: `calm-switch`
- `darkSwitch`: Toggle Switch for dark mode
  - **id**: `dark-switch`
- `accessSwitch`: Toggle Switch for accessibility
  - **id**: `access-switch`

---

### `<pomo-toggle>`
- `style`: Link to external CSS style (same sheet as settings)
  - **id**: `toggle-styles`
- `toggleSwitch`: label that specifies toggle background size
  - **class**: `switch`
- `toggleSlider`: div that creates the toggle circles
  - **class**: `slider`
  - **id**: `${mode1}-slider (mode1 depends on which toggle: calm, dark, access)
- `onMode`: span that displays "on" if toggle is on
  - **class**: `on-mode`
  - **id**: `${mode1}-mode`
- `offMode`: span that displays "off" if toggle is off
  - **class**: `off-mode`
  - **id**: `${mode2}-mode`