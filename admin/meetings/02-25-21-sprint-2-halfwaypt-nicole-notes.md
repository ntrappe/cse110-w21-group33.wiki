# Sprint #2 Halfway Checkin Agenda
**NOTE**: for Nicole to use to lead the meeting

### Agenda
- Find out what people need
  - Do we like office hours?
  - Do we like independent vs pair programming?
  - Do people like what they're working on?
- Go over good Github practice (e.g. using git pull)
- Go over coding standards
  - need function headers & comments
  - camel case not underscores (e.g. NOT `let hello_world`, USE `let hellowWorld`) 
  - when to use `this` or not
  - when to use lamda functions (`fxn = () => { }`) vs `functions`
- Go over PR
  - we will not accept PRs when they haven't been tested with Central Control, have 
    function headers, messy code, don't abide by standards
  - go over how to see feedback
  - reminder on setting the labels (e.g. `PR: To be Reviewed` and tying it to the **Backlog**
  - give stats on current Dark Mode PR
- Architecture planning
  - for reused components like buttons especially, think about creating a separate component
- What we need to improve on:
  - check-in rate is **60%** which is NOT ok
  - **Issues** are not being updated
  - delete stale branches
  - work distribution isn't even
    - assign documentation work (ADRs, feedback, docs)
    - assign unit & cypress testing work (besides Bryant)
- Features to start on:
  - Refinement:
    - adding transitions to sidebar slide out, how stats unfurl, how lightboxes pop up
    - add feedback to button presses, hovers, active items, etc.
  - New Features:
    - tab notifications
    - audio integration
    - disabling features during break
    - so far for sidebar: calm mode, dark mode, volumne control, sound type, mute vs not
    - ERRORS: create a style of notification for (a) when user is clicking a control during a break (disabled) telling them why it's disabled
      - show UI ex
      - think about where else to add this (on back button?)
  - Decide on what stats we like, cool graphs to use (e.g. donut graph for overall time spent on pomos vs break types), etc.
  - Adding Icons to Sidebar & Info
  - Add lightbox effect to sidebar
  - Testing:
    - add code coverage or overall stats to README
    - add more to Cypress to check features of different branches
    - for manual testing, keep track of how the UI should change for window resizing, if it's not an active page (cursor away), etc. [pretend you are the user] 
      - also add any bugs you've found to the [manual testing doc](https://docs.google.com/document/d/1YuogkY76l08dNCEJ5e5ED7QN4pOc4eNwU28mooD6a_k/edit#heading=h.f137am1fnwpx)
