# Test task
The goal of the task was to use 4 videos to label data for vehicle detection and train small detector model on this data set. One more video is used purely for evaluation.

## Data
Four training videos differ in their nature, therefore presented different challenges for detectors during labeling process.
<table>
  <tr>
    <td align="center"><img src="assets/video1.gif" width="100%"><br>video1</td>
    <td align="center"><img src="assets/video2.gif" width="100%"><br>video2</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/video3.gif" width="100%"><br>video3</td>
    <td align="center"><img src="assets/video4.gif" width="100%"><br>video4</td>
  </tr>
</table>

First and third videos contain mostly close-ups or medium sized vehicles, due to zoom level, whereas second and forth videos film roads from far away and vehicles appear tiny. The fourth video has static camera, but in other three the camera is moving significantly. The main advantage of these videos is the fact that they mostly contain vehicles in the scene, without other object that might add noise or confusion to detector.

## Labels
I started labeling process with YOLOv26m model with default image size 640, which didn't prove to be useful. Main insights from this experiment:
1. First video contains high traffic and model often lost track in-between the frames.
2. All of the videos contain small cars in the frame at some point or another: current setup was very bad at detecting them, as during size reduction for the default input and subsequent convolutions tiny objects disapeared. On second and fourth videos nothing was detected.

To fix the first problem I decided to exploit the temporal component of the video and use the .track method of YOLO, which allows to make use of information on subsequent frames and propagate it to the frames, where bounding box was lost. 

For tiny objects detection I tested different sizes of YOLO26 and input image size - YOLO26l with imgsz 1920 worked the best, especially for first three videos. However, it didn't cover the fourth one. That's why I tried experimenting with SAHI (Slicing Aided Hyper Inference), but this approach didn't succeed as well, the cars on the central road were undetectable. 

However, the camera on this video is practically fully static, the only moving parts are cars, which is a good prerequisite to try some classical methods. I experimented with optical flow, but it didn't show good results for the main road as well. What worked were pixel differences between frames - movement of all cars is seen after this operation, while the background is practically zeroed out. After some experimentation with gaussian blur and size of kernel for morphological closing I managed to calculate bounding boxes for cars on fourth video source. The bounding boxes aren't very accurate, but for detector it is more important to know that the object is present, then the precise size of the bounding box.

## Training


## Eval Setup


## Results


## What's next

