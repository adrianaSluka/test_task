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
<table>
  <tr>
    <td align="center"><img src="assets/video1.png" width="100%"><br>video1</td>
    <td align="center"><img src="assets/video2.png" width="75%"><br>video2</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/video3.png" width="100%"><br>video3</td>
    <td align="center"><img src="assets/video4.png" width="75%"><br>video4</td>
  </tr>
</table>

## Training
For training I used YOLO11n. To reduce it to the size with <500,000 parameters I re-wrote a set of hyperpamaters for nano version, so that the number of network parameters was reduced - n: [0.50, 0.1875, 256]. 
depth = 0.5 reduces every repeated layer by two. In YOLO11 layers C3k2 and C2PSA are repeated twice every time, so with 0.5 each of these layers is used only once. 
max_channel = 256 caps each layer at most 256 input/output channels.
width = 0.1875 is a multiplier that also controls number of channels, after the cap has been applied.
In total, this has reduced the number of parameters for YOLO11n from 2,624,080 to 470,392. Additionaly, changing number of classes from 80 to 1 removes 34,045, so the final size of the model is 436,347.

Training time on L4 GPU took ~3 hours.

## Eval Setup
For evaluation 2 videos were used: one given in the task and the other https://www.pexels.com/video/cars-on-street-and-highway-12293817/
<table>
  <tr>
    <td align="center"><img src="assets/eval1.gif" width="75%"><br>eval1</td>
    <td align="center"><img src="assets/eval2.gif" width="75%"><br>eval2</td>
  </tr>
</table>
Due to limited time I didn't perform distance estimation, but visually second video seems to be filmed from higher altitude, so I compared them without statement about distance.

Evaluation consists of calculating IoU matrices between predicted and ground truth values for each frame, based on which true/false positives and false negatives are calculated (with the largest confidence and IoU, which also should be larger than threshold). For comparison detection rate, precision and false alarms/min were used/

## Results
Franly speaking, the model isn't good, but comparison of two test sources gives us valuable insights about its performance. On the first video model has high detection rate and low precision, meaning that it has a lot of False Positives, which can be seen on the demo below. On the second video recall is lower, but precision is higher, because true and false positives are more balanced. Two videos differ in size of the cars and the presence of objects from another "classes" in the frame. The false alarms/min is also a False Positives driven metric and is very high on both evaluation sets.
| metric            | eval1    | eval2   |
|-------------------|----------|---------|
| detection rate    | 0.84     | 0.64    |
| precision         | 0.15     | 0.56    |
| false alarms/min  | 468      | 304     |

Most false positives on the first video are objects, that were highly underrepresented in training set - during ground truth labeling YOLO26l detected many things, that are not vehicles, much more than on other videos:
| video  | 'car'  | 'cell phone' | 'fire hydrant' | 'motorcycle' | 'parking meter' | 'person' | 'stop sign' | 'traffic light' | 'train' | 'truck' | 'umbrella' | 'bus' |
|--------|--------|--------------|----------------|--------------|-----------------|----------|-------------|-----------------|---------|---------|------------|-------|
| first  |  1356  |      115     |       2        |       3      |        3        |   179    |      6      |        92       |   493   |   139   |    402     |   -   |
| second | 11086  |      -       |       -        |       -      |        -        |    2     |      -      |       3071      |    -    |  1570   |     -      |   2   |

On demos it is seen how flickering and rapidly changing are the bounding boxes and what "distracts" model the most.
<table>
  <tr>
    <td align="center"><img src="assets/bboxes.gif" width="75%"><br>results1</td>
    <td align="center"><img src="assets/bboxes2.gif" width="75%"><br>results2</td>
  </tr>
</table>

## What's next
Possible points for future work on this task:
* more thoroughly inspect the labeled training data, specifically objects with low confidence
* enlarge the training data set with more diverse sceneries, so that it covers more of possible real life scenarios and makes model more robust to settings
* compare the from-scratch detector against a COCO-pretrained YOLO11 (for example) trained on the same data, to test whether the high-confidence false positives come from target-specific features learned from a small dataset
* make a deeper research on tiny object detection to enhance the labeling quality on complicated videos

## AI usage
Claude chat was used to faster write code and figure out things I didn't have a practical experience in :)

