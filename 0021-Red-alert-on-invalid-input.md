# Red Border around inputs on invalid inputs

* Status: Accepted
* Date: 2021-03-09

## Context and Problem Statement

We wanted a way to let the user know that we were reverting their input to a max or min value allowed. 

## Decision Drivers <!-- optional -->

* [driver 1, e.g., a force, facing concern, …]
* [driver 2, e.g., a force, facing concern, …]
* … <!-- numbers of drivers can vary -->

## Considered Options

* Window alert
* Separate element for more info 
* Red border alert

## Decision Outcome

Chosen option: We chose option 3 because it seemed the simplest and most smooth option that fully conveyed the idea that we would not allow values over or under a certain point, without being annoying.

## Pros and Cons of the Options <!-- optional -->

Pros: Simple implementation, clear meaning, doesn't interrupt anything
Cons: None, really, if the user is paying attention

<!-- markdownlint-disable-file MD013 -->