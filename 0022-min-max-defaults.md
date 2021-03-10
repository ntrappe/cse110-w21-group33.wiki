# Inputs default to min or max, not mid

* Status: Accepted
* Deciders: Brandon Liu, Michael Donaldson
* Date: 2021-03-09

## Context and Problem Statement

When the user enters an invalid input, the value will default to either the min or max, rather than the mid.

## Decision Drivers/Outcome

Most of the time when a user enters an invalid input, it will be because they want more or less time/volume than what we allow. Primarily more, because our min is pretty low already. In the case that a user wants more time, it makes more sense to give them the maximum time allowed, instead of giving them the middle time.

<!-- markdownlint-disable-file MD013 -->
