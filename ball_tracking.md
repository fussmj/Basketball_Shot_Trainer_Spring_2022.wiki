### General Overview for ball_tracking.py
The purpose of this script is to provide a tool for creating a method that can effectively find a basketball in an image. This is accomplished by taking in an RGB image and converting it to a HSV image. Hue, saturation, and value are the three channels that this image format is comprised of. Each channel is displayed with a slider bars for min and max value that can be adjusted in real time. 

Working values are preconfigures so it should be able to identify a basketball when you run it. However, there may need to be some adjustments made depending on the lighting of the space where detection is taking place. This script provides the tools for making those adjustments in a single package.

### Running the Script

Ensure that you have opencv and numpy installed. When you run the script, you will see 6 windows appear. Each window has a separate purpose for adjusting and/or viewing results. Tune the values as follows:

1. Three of the windows that appear will be titled HueComp, SatComp, and ValComp. Each of these windows also has its own set of adjustable sliders for max and min values. All pixel values that fall within the range are displayed and appear as white. Adjust the sliders for each channel until the ball is almost entirely white but also minimize what shows up in the background. After adjustments are made, your window should look something like this:

![](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/blob/main/Wiki/Images/hue_sat_val.JPG)

2. Now look at the window called Enable. This window simply serves as an enable switch for the morphologyEx method provided by opencv, which iteratively performs user defined operations such as dilation, erosion, and blur. A value of 1 indicates that it is enabled.

![](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/blob/main/Wiki/Images/enable.JPG)

3. The next window is called Erosion and Dilation. What you will see streaming to the window is a bitwise AND operation of the hue, saturation, and composition images. The sliders will adjust the kernel size for use in the erosion, dilation, and blur operation. It also allows the user to define how many iterations to perform the morphologyEx method. Adjust the sliders such that you can still see as much of the ball as possible and as little of everything else as possible. Your window should appear something like this:

![](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/blob/main/Wiki/Images/erosion_dilation_blur.JPG)

4. The last window is named Final. If the rest of the windows were adjusted properly, then you should see that the ball is constantly being tracked as the video streams.

![](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/blob/main/Wiki/Images/ball_found.JPG)

5. Once you have found the values that work, record them and update the starting tracker bar values between lines 19 and 36 of the script. The values that you would need to change are highlighted in red in the image below:

![](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/blob/main/Wiki/Images/update_tracker_bars.JPG)
