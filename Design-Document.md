# Croquis Studio

## Introduction

This document will be going over the priority features of Croquis Studio.
It will also make a note over the Design considerations.
The program will always be pay what you can and want and in the GPL 3.0 license to ensure that the future of the application will be free and stay free.
All of the features that are suggested will have a date added before them and the picutre mockups will have a mote with the date of them. 

## System Overview:
Croquis Studio is an application that will be an open source alternative to current proprietary options when it comes to figure drawing. It will start out as a simple image slideshow application with a timer and will have more options possibly in the future later on that one would expect from image viewing software. The most important thing of the program will be to select a folder and go through the images in a random order (and it's sub-folders) with a single timer option.

## Design Considerations:

### Main menu
* [24-04] Select a folder and it's subfolders, show how many images there are in them.
* [24-04] Select the amount of time intervals per session, starting with 15 seconds, 30 seconds, 1 minute, 2 minutes, 5 minutes and 10 minutes.

### Session view
* [24-04] Resizing the window resizes the images.
* [24-04] Add a timer that counts down as a number and is visible in the session view.
* [24-04] The timer makes a noise when it hits 0. 
* [24-04] Preload the previous and next image to prevent image loading time.
* [24-04] When clicking on next, the timer resets and the next image is selected.
* [24-04] Clicking on stop session stops the session and brings you back to the main menu.

### Future ideas
* [25-04] Check drawn pictures at end of the session.
* [25-04] Image posterization