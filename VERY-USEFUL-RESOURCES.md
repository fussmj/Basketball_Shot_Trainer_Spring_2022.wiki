# VERY USEFUL RESOURCES

## Software Installation

### openCV

I recommend at least reading this before trying to install opencv on your own. It is not straight forward on the raspberry pi.

[https://qengineering.eu/install-opencv-4.5-on-raspberry-64-os.html](https://qengineering.eu/install-opencv-4.5-on-raspberry-64-os.html)

### Tensorflow

This is another one that can be difficult to install if you are unfamiliar with linux based operating systems. We will actually be using tensorflow light runtime interpreter to process images through the machine learning model. Doing it this way prevents you from training your own model, but we won't be needing to do that for this project.  

[https://qengineering.eu/install-tensorflow-2-lite-on-raspberry-64-os.html](https://qengineering.eu/install-tensorflow-2-lite-on-raspberry-64-os.html)

### General Software Packages

You may have noticed that the previous two installation guides come from the same website. I have found Qengineering to be hands down the most in-depth and useful resource for learning how to install image processing libraries on the raspberry pi.

### MoveNet Machine Learning Models

While this isn't actually a software package, the model that is used for pose estimation can be downloaded from

[https://tfhub.dev/google/movenet/singlepose/lightning/4](https://tfhub.dev/google/movenet/singlepose/lightning/4)

## Information and Tutorials

### OpenCV

This is a really good starting point for learning OpenCV. 

[https://learnopencv.com/getting-started-with-opencv/](https://learnopencv.com/getting-started-with-opencv/)

### Ball Tracking with Computer Vision

The first implementation of ball tracking depended on a deep learning network. This tutorial walks you through how to do that. It isn't being used currently but might still contain helpful information

[https://pyimagesearch.com/2015/09/14/ball-tracking-with-opencv/](https://pyimagesearch.com/2015/09/14/ball-tracking-with-opencv/)

### Ball Tracking with OpenCV

This is a ball tracking method that is similar to what is currently used. 

[https://www.instructables.com/Raspberry-Pi-Ball-tracking/](https://www.instructables.com/Raspberry-Pi-Ball-tracking/)

### Trajectory Calculation

Here is another tutorial that walks you through finding a ball in an image. It then goes into detail pertaining to how to predict future positions of the ball. This has not yet been implemented in the project and this guide is where I personally intended to start. This guide uses a machine learning approach for determining the position of the ball.

[https://paulminogue.com/index.php/2020/06/22/using-opencv-scipy-and-scikit-learn-to-develop-a-simple-gaelic-football-tracking-system/](https://paulminogue.com/index.php/2020/06/22/using-opencv-scipy-and-scikit-learn-to-develop-a-simple-gaelic-football-tracking-system/)



### Pose Estimation Tutorial

A tutorial provided by tensorflow for using the models that they offer. This is the source for many of the methods in use

[https://www.tensorflow.org/hub/tutorials/movenet](https://www.tensorflow.org/hub/tutorials/movenet)



## Other Helpful Python Tools

### A Python Cheat Sheet

This one is self explanatory.

[https://piazza.com/class_profile/get_resource/jde6vr6f8rk2b6/je4qxiv06m923z](https://piazza.com/class_profile/get_resource/jde6vr6f8rk2b6/je4qxiv06m923z)

### Virtual Environments

1. A beginner's guide for virtual environments

[https://realpython.com/python-virtual-environments-a-primer/#using-virtual-environments](https://realpython.com/python-virtual-environments-a-primer/#using-virtual-environments)

2. A guide to managing multiple versions of python using pyenv

[https://realpython.com/intro-to-pyenv/#using-pyenv-to-install-python](https://realpython.com/intro-to-pyenv/#using-pyenv-to-install-python)


### Pandas

Two information sites that are useful for learning Pandas methods

[https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html)

[https://towardsdatascience.com/all-pandas-groupby-you-should-know-for-grouping-data-and-performing-operations-2a8ec1327b50](https://towardsdatascience.com/all-pandas-groupby-you-should-know-for-grouping-data-and-performing-operations-2a8ec1327b5)






