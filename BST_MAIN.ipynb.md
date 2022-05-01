# Description of BST_MAIN.ipynb
The purpose of this jupyter notebook file is to integrate all video streaming, ball/trajectory tracking, and pose estimation calculations into one file. It is intended to be used as a development tool, and NOT intended to be used for running the final product. The final product should be packaged into a self contained program.

In it's current state, the code will perform both ball tracking and pose estimation in real-time which results in a low frame rate. It may not be possible to achieve a high enough frame rate in real time for the final product. To perform all of the necessary calculations involves use of pretrained neural networks and a multitude of image processing operations that tend to be computationally expensive. 

All of the methods used are explained in detail in their own respective pages of this wiki.