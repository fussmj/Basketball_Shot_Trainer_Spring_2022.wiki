### Ball Tracking Classes
The method that was being used to find the ball in the image originally was best on a pretrained deep neural network that was very good at identifying a ball in an image, but was not very fast. Late in the semester is when the ball_tracking.py script was written containing the process for identifying the ball's location using a completely different method. This means that some of the classes that were written previously can no longer be used.

### Trajectory Prediction Calculation
This project will need to predict approximately where the ball is goin to land relative to the basket. For this we will need the ball's velocity. By calculating the differences in position of the ball from frame to frame. Each image can be timestamped to determine the time difference between frames. That can determine the trajectory of the ball form left to right and up to down. To determine if the ball is moving closer or further from the camera the size of the predicted ball in the image can be used. For all of these calculations you will need to take a rolling average of the size since there is some error in the algorithm's predictions. How many positions to average should be determined experimentally.

### Joint Angle Calculations
The machine learning model provided by tensorflow allows us to get the body position in the form of keypoints. These keypoints can be used to determine the vectors corresponding to the body parts. From there it should be very simple to calculate the angle between two vectors. For example, to determine the angle of the elbow you will need the keypoints corresponding to the wrist, elbow, and shoulder. Wrist to elbow make up one of the vectors and elbow to should make up the other. 

### Reading and Writing Individual Player Performance Data
This simply requires determining a good format for player performance data and writing to the storage medium on the raspberry pi. I personally like to use the pandas library for building data frames that can easily be written to .csv files and just as easily read from. Pandas has all of the functionality you will need build in. 

### Providing User Feedback
The results achieved from running a the program should be compared to a predefined, known correct shooting form. It should also take into consideration the player's past performance.

### Figuring Things Out
I found a lot of resources that taught me everything about how to do what has been done so far. I also researched how to accomplish many of the future tasks but wasn't able to implement them in time. All of these resources are provided with descriptions on the [resources](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/wiki/VERY-USEFUL-RESOURCES) page