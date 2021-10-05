**Note: Workflows are currently having worked on may change at any point adding or removing some features.**

# Introduction

This repository provides multiple ways of validating your contributions. 

From simple compilation and unit-test checks done automatically for every commit, you can also "request" more advanced checks by using proper tags in your commit body. _(If you are pushing multiple commits in one go, all tags will be joined.)_

## Using tags to configure validation

The current setup recognizes tags provided in square brackets. _(`[` and `]`)_
Multiple tags can be provided, either by putting every tag into its own brackets, or separating them with a comma inside a single bracket.
* Example 1: `[tag1][tag2]`
* Example 2: `[tag1,tag2]`

Currently there is no validation of the provided tags, but that will be added at some point. This will ensure, that you get the checks you requested or get a notification that something went wrong.

## Available validation options



### 