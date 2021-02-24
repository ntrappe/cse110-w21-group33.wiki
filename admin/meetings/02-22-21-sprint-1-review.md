# Sprint Review Meeting
#### Team: Powell's Owls | Group 33

## Overview
**Note:** because of conflicts with interviews, only half the members could attend our normal Monday meeting so we split this review across Monday and Tuesday.
| Date       | Time      | Type of Meeting   | Where   |
| ---------- | --------- | ----------------- | ------- |
| 02/22/2021 | 11-1pm PST | Sprint Review    | Zoom    |
| 02/23/2021 | 11-1pm PST | Sprint Review    | Zoom    |


## Agile Review
_Here are a few comments that group members made about the overall success and areas of imporvment for our Agile process._
> I really like the Issues section. It's handy both for me to update the status of my work in the thread for that component but also for others to add their feedback. It's also nice that at a glance, we can tell what sprint each issue is tied to, whether help is needed, the PRs for it, % of progress made, who it's assigned to, etc. I find it way more useful than the backlog. The backlog honestly isn't used as much as it may be should because we only add things later to make it match the status of the Issues tab.

> We had a few major roadblocks that halted everyone else's progress because we changed the GitHub repo structure, refactored the code base, and took a while to decide on the best custom component design and how to layout all the individual components. This may have slowed us down now but in the long term, it'll be super helpful and help us expand. For improvements, I think we need to be more conscious of matching the linter's styling + following syntax agreements (like camel case) + making our code look more cohesive.

> I think the Agile process has worked for the most part for our project. Our biggest issue getting started was figuring out the overall structure of out timer, and then settling in with the use of web components. Since we started with a week of exploratory programming before beginning any long-term coding, we ended up straying from the original sprint plan. I think going forward, the future sprints will go more smoothly because we have more stability in our codebase and aren’t going to be doing as many breaking changes going forward. I’m happy with the work I accomplished during this sprint. I learned a lot of web components, and put that knowledge to the test by figuring out how to establish a bi-directional control flow between our individual sub-components and the main control module. In addition, I lead the mapping of our pomodoro timer components. I feel like that experience was really informative, because I had never really put in a lot of time planning out a coding project. I was much more used to just diving in and playing things by ear in terms of structure, so this was a great practice in taking time to plan things out before starting. In terms of personal improvement, I need to be better about setting specific deadlines and sticking to them. I get the necessary work done, but I commonly take too much time before starting the task or I don’t set a deadline to complete it.

> I feel like something that worked well in our work process was the meetings since it gave us a chance to look over each other's code and give live feedback rather than waiting for a pull request. I think our major roadblock was that we didn't have a clear idea of how we wanted to structure our Pomodoro timer.  I personally need to improve on following the linting format and get better at following the timer structure that we agreed upon.

> I think our design process early on was very solid, and will definitely make integration more smooth. I do feel that a major roadblock was people not knowing what to do in between meetings, and not establishing more definitive deadlines for work. Our unit testing and integration definitely needs to speed up in sprint 2, and people need to start writing their own basic unit tests for JS code

## Individual Contributions Review
**Note:** In case this doc is missing information, images, or gifs, everything is available at this [Google Doc](https://docs.google.com/document/d/1YuogkY76l08dNCEJ5e5ED7QN4pOc4eNwU28mooD6a_k/edit#).

### *Component Structure* 
Steven led the team in adopting a web component based structure for the project. This included determining the callable functions and custom events for each of the individual components. All of these components were documented in the repository, so that team members could use this as a reference for their individual parts. 

Structure is viewable here: https://github.com/ntrappe/cse110-w21-group33/wiki/components

### *Subcomponents*

### Central Control
Steven is responsible for creating the central control module which will tie all of the component logic together. He is currently waiting for more of the subcomponents to be completed before fully crafting the control. Right now, the control just serves to initialize each of the subcomponents and place them in their respective locations on the page. By initializing the components here rather than directly in HTML. 

### Timer Mode
Richard worked on the javascript exploratory code for the timer mode, which included utilizing local storage to keep track of the total amount of pomodoro (work mode) completed. Incorporated the work with the timer method that was in progress at the time. When the timer hits 00:00, the mode would automatically switch between Pomodoro, Short Break, or Long Break as the title and be able to change to the correct time (1min for pomodoro, 2min for short break, 3min for long break for testing purposes) depending on the value of the total amount of pomodoro completed and the mod of 4 and the current displayed text of Pomodoro, Short Break, or Long Break. 

### Timer Text & Button 
Nicole created a custom Timer component with shadow DOM elements for timer mode, text, and button. The button is a ‘toggle’ meaning that it uses an on-click listener to switch between ‘Start’ and ‘Reset’. Timer listens to on-click button events to call respective start and reset functions as well as hitting 0:00 to call a finish function; all these functions either decrement or reset the timer. Decrementing currently uses setInterval which works fine when set to 1 second (rather than milliseconds which gets buggy). Created events to signal a timer start, reset, finish, or tick for Central Control. CSS styling (for Dark Mode) was added to all timer elements. Also set up functions for Central Control to call to set time on clock and the mode.

![Timer Button](https://media.giphy.com/media/9yX4Uc9U0l2zQSinPF/giphy.gif)

### Pomo Progress
Nicole created a design--4 squares--to represent the current number of pomodoros completed to help the user know when a long break is coming up. The Control calls a function and pass in the number of breaks taken so this component can display the appropriate number of green squares. Steven set up Central Control to determine when to call this method and what to pass in.

![Progress](https://github.com/ntrappe/cse110-w21-group33/blob/main/media/videos/timer_2.mov)

### Browser Tab
Nicole did exploratory programming to see if the browser tab could update to sync with the timer. She was able to get the tab text to match the timer text but not for the icon to also change. Steven is currently working on having Central Control handle the updating of the tab and its display for a calm (e.g. 2m) vs normal (e.g. 1:40) version.

### Finish Button
Michael created a custom finish button component with shadow DOM elements for the finish button, modal, modal content, and close button. Added on-click listeners to the finish button for opening up the modal, and on-click listeners to the close button as well as darkened outer part for closing the modal. Created basic CSS styling for modal design so that it accurately displays a closeable lightbox. 

Vy created elements for displaying the session statistics. Added a function that accepts session statistics from the central control and renders it onto the lightbox. Tested and created documentation for the component.

![Lightbox Code](https://github.com/ntrappe/cse110-w21-group33/blob/main/media/images/vy-lightbox-code.png)

![Finish Button](https://media3.giphy.com/media/bha2JzRVMRr8Aq57A4/giphy.gif)

### Info Page
Vy created a component to display the information page. The component includes a button ‘Info’ to open a light box containing information. The modal window has a button to close the lightbox but you can also click outside of the lightbox to close it. The component also has functions to enable and disable the Info button for better control. This component reuses the styling from Nicole’s work for the Finish Button. 

![Demo](https://media.giphy.com/media/CQjBczKqLwD348disV/giphy.gif)

### Button Effect
Felix worked on button hover, active and after effect. Work on a pseudo button before applying to the real one. Transform is played after hovering, clicking the button. Add on-click listeners to toggle the class of the button and background to play an animation of transforming color. The background color of the page changes after clicking the button.

![Button Effects](https://github.com/ntrappe/cse110-w21-group33/blob/main/media/gifs/felix-button.gif)

![Lightbox](https://github.com/ntrappe/cse110-w21-group33/blob/main/media/images/felix-lightbox.png)


### Sidebar Functionality
Brandon worked on creating the custom component pomo-settings to implement the rough design of the sidebar as well as the opening and closing of the sidebar. Had event listeners to open when clicking gear and close when clicking either X or outside of the sidebar. 

### Sidebar Settings
**Volume Setting:** Brandon worked on implementing the volume changing upon sliding the range using handleVolumeChange function. Currently has it set to automatically play the party-horn sound from the lab when you change. In the future, hopes to add option for volume number. 

### Toggle Switch
Richard worked on the toggle switch custom component creating the HTML elements for the toggle button, creating a rough styling outline with css inside the shadow dom for the button in order to change its appearance later on and including the transition of the toggle button. Also used event listeners, specifically on click to check when the toggle is clicked and when it is clicked, it will change the style of the webpage and text displayed to the correct mode.

![Toggle Switch](https://media.giphy.com/media/4LeBSPqzygNFOKo29e/giphy.gif)

### Local Storage
Richard is currently looking more into how to clear local storage at a certain time each day. Roadblock was the toggle switch took more time than expected and didn’t have time to fully test clearing local storage. Current idea on how to implement the clearing of local storage would be to save the year, month, and date of the first time the page opens or when we clear the local storage. This would be achieved by creating a new date then calling .getFullYear(), .getMonth()+1, and .getDate(). We would then compare the current date and see if either year, month, or date is greater than the current saved date. When it’s greater than the current saved date, we will then check if the current hour is greater than 4 (4am). And if so, then the local storage for pomodoro count will be cleared back to 0 and the current year, month, and date will replace the old date in local storage as well.

![Storage](https://media.giphy.com/media/9q7EhkTC31haxl2Uij/giphy.gif)

![Storage More](https://media.giphy.com/media/fi3mWGT0AZF6nOX7mQ/giphy.gif)

**DISCLAIMER:** *This GIF was run by checking if the current second > 1 rather than checking if Year,Month,Date > prev_Year,Month,Date then checking if current hour > 4. Additionally this GIF shows it clearing test_item_to_clear when current second > 1 rather than clearing the Pomodoro_Count. And through the gif you can see that the prev_year was replaced with the new one and the test_item_to_clear count was reset to 0.*

### CI/CD Pipeline
Bryant created and is maintaining the CI/CD pipeline through GitHub Actions workflows. The pipeline’s current features are a linter for HTML, CSS, and JS, running JS unit tests using Jest, and automatically creating documentation of JS code using JSDocs. The workflows trigger on pushes to branches and pull requests to main, allowing for consistent verification of code correctness, style, and syntax before merging. 

**NOTE** *See CI/CD Pipeline and Github Pipeline Walkthrough for a detailed description of features, future wants, and graphic of the entire coding workflow from writing code to making a pull request.*

### UI Testing
Bryant is working on creating UI tests using Cypress, which allows an automated series of actions to be taken on a webpage to emulate a real user’s experience. The biggest roadblock was the initial learning curve of Cypress, but now he will be planning on adding UI tests to verify that the UI is behaving as it should in response to a user’s actions.

**Example of Cypress test for timer functionality:**
 ![Cypress Test](https://github.com/ntrappe/cse110-w21-group33/blob/main/media/images/cypress-test.png)


## Attendance (across both days)
- [x] Michael Donaldson
- [x] Richard Duong
- [x] Brandon Liu
- [x] Bryant Shao
- [x] Steven Steiner
- [x] Nicole Trappe
- [x] Vy Truong
- [x] Felix Zhang
- [x] Lulu Zhu
