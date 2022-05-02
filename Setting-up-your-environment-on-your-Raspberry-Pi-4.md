## Setting up your environment on your Raspberry Pi 4

There is not a method here that has to be followed exactly. We are aiming for an environment with some specific packages installed. To start, here is a list of the most important things that we need to install along with a short explanation for why we need it:
1. **Python 3.7** - the pi will likely have python 3.9 or greater installed already. At the time of writing this, that will not work for this project because some of the other packages that we need are not yet compatible with this version of python. I personally use python 3.7.9 for almost everything that I do in python because it seems to be a version that is compatible with most of everything that I ever use. That statement holds true on both my Windows PC and raspberry pi OS.
2. **Opencv** - open source library that contains a lot of convenient methods for image processing. This is the package that will be used for finding the location of the basketball in the image. It is also a dependency for other packages, so we will want to install this prior to other packages
3. **Tensorflow** - open source library that has a variety of pre-trained machine learning models for pose detection as well as many tools to use those models. 
4. **Additional Misc Packages** - Some of these packages are dependencies and some of them are used for common mathematical operations. 
    * pip - used for installing most of the packages
    * os - file/folder operations
    * numpy - math operations
    * time - frame rate calculations
    * matplotlib - math operations and plotting
    * threading - parallel operations so that the video stream can be handled seperately

***Instructions for software installation are provided on the [resources](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/wiki/VERY-USEFUL-RESOURCES) page***