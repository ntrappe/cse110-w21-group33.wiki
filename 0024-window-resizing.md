# Window resizing

* Status: Accepted
* Date: 2021-03-09

## Context and Problem Statement

[Describe the context and problem statement, e.g., in free form using two to three sentences. You may want to articulate the problem in form of a question.]

## Considered Options

### Horizontal resizing
* Allow users to make width very small and resize every element  
* Prevent users to make width smaller than some amount (About 450)  

### Vertical resizing
* Allow users to resize height to very small and resize every elements  
* Prevent users to resize height to a very small value (Around 480)  
* Allow users to resize height but don't do anything because the users can scroll down  
* Allow users to resize height and automatically scroll down  

## Decision Outcome

Chosen option: Option 2 for horizontal resizing and option 3 for vertical resizing were chosen by vote. To elaborate, option 2 for horizontal resizing was chosen as it forces the timer to still be in view and in proper size. Option 3 for vertical resizing was chosen as it allows the user to customize how much of the timer they want to see without changing the size of the timer itself or any other feature.