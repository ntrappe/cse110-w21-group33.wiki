##### Team: Powell's Owls | Group 33

### Overview
| Date       | Time      | Type of Meeting         | Where   |
| ---------- | --------- | -----------------       | ------- |
| 03/17/2021 | 8:00-8:45pm PST | Check-in | Zoom    |


### Key Points

- Status Updates
  - Bryant
    - Individual component testing for UI, but updates happened and some buttons don’t work anymore so might have to update tests as well 
    - Also will plan on start testing control
    - Will be going back to code quality issue for control
  - Lulu
    - Finished button redesign
    - Fixed issue with pull request
    - Finished onboarding document, but Chad hasn’t messaged back on onboarding stuff
  - Vy
    - Worked with Lulu on button redesign
    - Noted that she fixed button issue but Nicole already fixed it
  - Richard
    - Updated local storage tests
    - Fixed accessibility testing
  - Michael
    - ADRs
    - Fixes to sidebar
    - Content on video
  - Brandon
    - Planned on adding sounds that Lulu sent, but didn't know which branch
    - Wasn't sure where to help with testing, so can lend more help tonight
  - Steven
    - Audio is working but Safari is weird
    - Statistics implemented according to design that was decided on Monday
    - Bunch of control stuff
  - Felix
    - Resize pull request went through
    - Waiting for control module to begin testing
  - Nicole
    - Did a bunch of mockups (like for light mode, statistics, etc.)
    - Wrote tests for control
    - Cleaned up code

- Review of Pipeline
  - Suggestion to add how project is structured via components and shadow dom, working them together via control.js, and why we decided to do this
  - Add description event-driven development - how we use custom events
  - Also make sure to make component guide up to date
  - Can specify that all code lives in src
  - Make a note that we’ve been using manual checks and never got to use CodeFactor, Code Inspector, etc.
  - Make a note when we used Cypress tests (bunch of stuff, like events, css checks, ), Jest tests (non shadow dom), UI tests, etc.

- Review of Issues
  - Control - in progress
  - Bad user behavior - basically handled and will be closed
  - Note: make an ADR of why we decided to allow customization of lengths and why we decided on range of 1 to 60 minutes - explain why we’re allowing for flexibility
  - Accessibility - done and will be closed
  - ADRs - just need to add a few more and will be closed
  - Statistics - done
  - Documentation - needs to be updated (readme, components guide)
  - Tab icon - to be decided
  - Code quality - in progress
  - Styling - in progress

- Review of Components Guide
  - Settings - missing setDark and accessibility
  - Info - missing accessibility
  - Add component for resize

### Attendance
- [x] Michael Donaldson
- [x] Richard Duong
- [x] Brandon Liu
- [x] Bryant Shao
- [x] Steven Steiner
- [x] Nicole Trappe
- [x] Vy Truong
- [x] Felix Zhang
- [x] Lulu Zhu
