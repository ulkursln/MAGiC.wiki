## What is does?

MAGiC automatically annotates gaze data of each image-frame in a scene video to identify whether a participant was looking at the interlocutor’s face (viz. in), or he/she was looking away the interlocutor’s face (viz. out).MAGiC offers interfaces and options to monitor and/or to measure the success ratio of outcomes(see Figure-1). 
If the success-ratio is not sufficient enough to meet the experiment-dependent considerations, user can either re-track with trained detector or label AOIs manually. 

<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/AOI.png" width="400" height="300"/>
<br/>
Figure-1: MAGiC automatically annotates each image-frame to identify whether a participant was looking at the interlocutor’s face (viz. in), or he/she was looking away the interlocutor’s face (viz. out). Moreover, the relative positions of gaze data to the face location is stored. If the gaze data was inside the detected face, ‘e’ character is assigned as an AOI-label. The face region is divided into 3 areas: namely mouth, nose and eyes. Then, which of these three areas corresponds to the gaze data is evaluated.  When the gaze location is outside the face boundary, 1 of 8 character values, namely, ‘a’ ‘b’ ‘c’ ‘d’ ‘f’ ‘g ‘h’ ‘i’, is assigned.
</p>

***

## Functionality

(Please see the Walkthrough pages in an application to provide brief description of a function and step-by-step guidance on how to conduct analysis.)
Each function produces the output files that might be needed for the next step. In this way, the user does not have to perform all the functions in a single session. Also, user will have the opportunity to examine the outputs generated in each step and accordingly to make further analysis. Such approach also increases the usage diversity. 
Accordion panels are arranged in accordance with the procedure sequence as follows:
  
1. **Face Tracking** 
   - **Face Tracking with default detector** 
         <br\>_to track face with the default face detector that is employed from the dlib toolkit_ 
   - **Face tracking with trained detector** 
     * **Export Images** 
          <br\>_to export frames of the given video file_
     * **Training** 
          <br\>_to train face detector by specifying face area in a pre-selected group of frames_
     * **Tracking** 
          <br\>_to track face in the selected video with the trained face detector_<br\>
2. **AOI Analysis**
   - **Pre-process Gaze Data**
         <br\>_to fill missing data in the eye tracker generated raw-data file_
   - **Face as AOI**<br\>
         _to define the boundary of face and then to test whether the raw gaze-data is within the face(see Figure-1)_<br\>
3. **Review Outcomes**
    - **Visualize Tracking**<br\>
         _to watch the video file overlaid by facial landmarks, AOI-label and gaze point location_
    - **Find AOIs Detection Ratio**<br\>
         _to deliver the number and percentage of labelled frames_
    - **Label AOIs Manually**<br\>
         _to label AOIs manually by using numpad (see Figure-2)_
    - **Re-analyze AOIs**<br\> 
         _to merge automatically extracted and manually labelled AOIs_
 
<br/>
<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/numpad.png"/>
<br/>
Figure-2: AOIs of frames can be labelled by using numeric keypad. For instance, pressing the button 5 will assign “e” and pressing enter button will skip the current frame without annotating. Moreover, UI allows to navigate between previous frames by clicking left-arrow key.
</p>

***

## What are the input files?
Since each function produces the output files that would be needed for the next step, outputs of the previous function would be an input for the next function. Those files will be given under the "What are the outputs" section.

**Video file**(https://drive.google.com/open?id=0B-DfZx3YFEzgYXhFTVhsM0ltNUE)<br/>
**Raw gaze-data file**(https://drive.google.com/open?id=0B-DfZx3YFEzgU2RoU1BuYmN3UzQ)
     In social communication research, when eye movements of single participant or two participants are recorded, a frame-by-frame raw gaze data could be exported with the data export tools provided by eye-trackers.



***

## What are the output files?

Each function produces the output files that might be needed for the next step. Please click following items to access the sample files.

**2d landmarks**(https://drive.google.com/open?id=0B-DfZx3YFEzgYnM0MEFKZDhwQ3c) <br\>
**3d landmarks**(https://drive.google.com/open?id=0B-DfZx3YFEzgS3ZCbzlGbmRXek0) <br\>
**Estimated Pose**(https://drive.google.com/open?id=0B-DfZx3YFEzgTGhUMExfZmZDR1U) <br\>
**Action Units**(https://drive.google.com/open?id=0B-DfZx3YFEzgVHlMRkkwV0VOWXM) <br\>
**Image Resolution**(https://drive.google.com/open?id=0B-DfZx3YFEzgWG03cTh0VlBUcVE) <br\>
**Exported Frames**(https://drive.google.com/open?id=0B-DfZx3YFEzgUUx4QmlTc09mZXc) <br\>
**Training xml**(https://drive.google.com/open?id=0B-DfZx3YFEzgamd2WF9lNjZjaFk) <br\>
**Test xml**(https://drive.google.com/open?id=0B-DfZx3YFEzgcjFjeFM3TVFrVEk) <br\>
**Face Detector**(https://drive.google.com/open?id=0B-DfZx3YFEzgcDJVVUdfR0VBQ1k) <br\>
**Filled Raw Gaze Data**(https://drive.google.com/open?id=0B-DfZx3YFEzgdEtkUDNWTFhIbFU) <br\>
**AOIs File**(https://drive.google.com/open?id=0B-DfZx3YFEzgU0F2dHpuWlpWeVk) <br\>
**Manually Labelled AOI File**(https://drive.google.com/open?id=0B-DfZx3YFEzgbXFZSEhOcHpJdWM) <br\>
**Re-analyzed AOIs File**(https://drive.google.com/open?id=0B-DfZx3YFEzgNlFrMjJmcURJX0E) <br\>

