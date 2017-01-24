# MAGiC: A Multimodal Framework for Analysing Gaze in Communication

MAGiC focuses on a relatively well-developed subdomain of object recognition: Face recognition. The recognition of faces has been subject to intense research in computer vision due to its potential for practical importance in daily life applications, such as its use in digital camera recordings for security. In social communication research, when eye movements of two participants are recorded, a frame-by-frame analysis of gaze-aversion and gaze-contact behavior is time consuming and error-prone. Similar problems exist in audio recording segmentations. Since manual segmentation of audio recordings into speech and pause components is not efficient and reliable, it might exclude potentially meaningful information. (Goldman-Eisler, 1968; Hieke, Kowal, & O’Connell, 1983). MAGiC is an automated method for eye tracking in dynamic facial scenes by employing automatic face recognition techniques.  

***

## Face Tracking Framework

In face tracking, a face in a video-frame is automatically detected first and then it is tracked throughout the stream. In the present study, we extend a face tracking toolkit called [OpenFace](https://github.com/ulkursln/OpenFace). It is an open source tool proposed for analyzing  facial behaviors. The OpenFace toolkit detects a total of 68 facial landmarks (see Figure-1). Determining the face boundaries based on facial landmarks instead of a rectangle with specific dimensions enables more precise calculations.

<br/>
<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/faceTracking.png" width="300" height="215"/>
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/landmarks.png" width="300" height="215"/>
<br/>
Figure-1: On the left side, a video frame that is overlaid with detected facial landmarks is given. A total of 68 landmark positions on a face is presented on the right side.
</p>

***

## Speech Segmentation Framework

Speech segmentation is a separation of the audio recordings into units of homogeneous parts such as speech, silence, and laugh. CMUSphinx is integrated with LIUM , an open source toolkit for speaker segmentation and diarization. We extend [CMUSphinx Speech Recognition System](https://github.com/ulkursln/sphinx4) to perform speech analysis. Figure-2 shows the workflow of speaker diarization.

<br/>
<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/sphinxWorkFlow.png" width="400" height="320"/>
<br/>
Figure-2: Classical process for speaker diarization and segmentation(adapted from, [LIUM web-site](http://www-lium.univ-lemans.fr/diarization/doku.php/overview)
</p>

***

## Software Architecture

Graphical User Interfaces (GUI) are stored under the View folder and back-end classes are collected under Controller folder. There is a one-to-one relation between GUI and the related controller class. AOI analysis includes OpenFace and dlib executable files with dependent libraries. Similarly, Speech analysis involves executable files of CMUSphinx. All user interfaces are designed programmatically and they all are a member of ParentUI. Home screen implements Navigation Listener interface and ParentUI has a Navigation Listener as a field (see Figure-3)

<br/>
<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/architecture.png" width="415" height="460"/>
<br/>
Figure-3: Software architecture of the MAGiC application
</p>

***

## Graphical User Interface

MAGiC is written as a desktop application in C# programming language. As shown in Figure-4, navigation pane is located on the left side and it is separated with working area with a collapsible splitter. There are 4 main modules split across tab pages: Speech Analysis, AOI analysis, Summary and Walkthroughs. 

<br/>
<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/homeScreen.png" width="649" height="400"/>
<br/>
Figure-4: The main panel of MAGiC
</p>

There exists easily accessible help page specific to each function describing the step-by-step process to run a function. It briefly states the purpose of use, characterizes the input parameters and it gives a link to access a sample file (see Figure-5). 

<br/>
<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/walkthroughPage.png" width="750" height="257"/>
<br/>
Figure-5: Walkthorugh Page including buttons for navigating to Walkthrough-tree and to related function-form.
</p>

Moreover, tooltips are created for almost all field in interfaces to enhance usability. Before running a function, data validation is performed in order to ensure correctness and consistency of the data. If validation fails, user-friendly error messages are displayed near to non-validated fields. Similarly, success status is displayed to inform a user (see Figure-6 and Figure-7). 

<br/>
<p align="center">
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/tooltip.png" width="750" height="290"/>
<br/>
Figure-6: A tooltip is diplayed when the mouse hovers over a field.
<br/><br/>
<img src="https://raw.github.com/ulkursln/MAGiC/master/MAGiC/images/errorProvider.png" width="750" height="260"/>
Figure-7: A red exclamation located next to the field is displayed, if validation fails. Error message is presented when the mouse hovers over a exclamation.
</p>