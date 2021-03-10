# Red Border around inputs on invalid inputs

* Status: Accepted
* Date: 2021-03-09

## Context and Problem Statement

We wanted a way to let the user know that we were reverting their input to a max or min value allowed. 

## Decision Drivers

* Wanted to allow the user to understand that there are limits on the input, not that it's broken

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