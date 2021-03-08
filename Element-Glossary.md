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
- `modal`: Lightbox background
  - **id**: `modal`
- `openButton`: Settings open button
  - **id**: `openButton`
- `closeButton`: Settings close button
  - **id**: `closeButton`
- `workNumber`: Number input for work length
  - **id**: `workNumber`
- `shortBreakNumber`: Number input for shortBreak length
  - **id**: `shortBreakNumber`
- `longBreakNumber`: Number input for longBreak length
  - **id**: `longBreakNumber`
- `volumeSlide`: Range input for volume
  - **id**: `volumeSlide`
- `volumeNumber`: Number input for volume
  - **id**: `volumeNumber`
- `soundSelect`: Select input for sound option
  - **id**: `soundSelect`
- `calmSwitch`: Toggle Switch for calm mode
  - **id**: `calmSwitch`
- `darkSwitch`: Toggle Switch for dark mode
  - **id**: `darkSwitch`