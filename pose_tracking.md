### General Overview for pose_tracking.py

The purpose of this script is to test the chosen implementation for pose estimation. There are a handful of pretrained models that tensorflow offers for pose estimation. The model was chosen for speed over performance so that the results could be displayed in real time. However, if it is later determined that real time processing is too much for the raspberry pi to perform smoothly then a new model can be selected that has a higher performance accuracy. 

### Description of Jupyter Notebook File Cells

1. importing the necessary libraries
2. defining dictionaries for body keypoints
3. define functions for cropping images prior to detection for improved performance
4. load in the machine learning model
5. implements pose detection on each frame in video stream