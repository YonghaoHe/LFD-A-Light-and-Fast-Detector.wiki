# Case Study: Face Detection
In this page, we describe how to get a face detection model for practical use.
Essentially, you have to consider two conflicting things: accuracy and speed, sometimes under the condition of limited memory.

## requirements
Before dive into the details, we **must** clearly know the requirements. Here, we set up some fake requirements that guide the following design:

* face detection using HD surveillance cameras
* outdoor scenes
* faces that are far away from the camera should be detected, say the face range is 16 pixels-256 pixels
* the resolution of video stream is 4K (3840x2160)
* the deployment GPU is RTX 2080Ti, and the speed > 30FPS
* accuracy: AP > 0.9

## data collection

## design network
* what is the application requirements ?
* what is the target deploment hardware ?


## deployment