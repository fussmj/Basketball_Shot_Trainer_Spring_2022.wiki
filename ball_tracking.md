### General Overview for ball_tracking.py
The purpose of this script is to provide a tool for creating a method that can effectively find a basketball in an image. This is accomplished by taking in an RGB image and converting it to a HSV image. Hue, saturation, and value are the three channels that this image format is comprised of. Each channel is displayed with a slider bars for min and max value that can be adjusted in real time. 

Working values are preconfigures so it should be able to identify a basketball when you run it. However, there may need to be some adjustments made depending on the lighting of the space where detection is taking place. This script provides the tools for making those adjustments in a single package.

### Running the Script

Ensure that you have opencv and numpy installed. When you run the script, you will see 6 windows appear. Each window has a separate purpose for adjusting and/or viewing results. Tune the values as follows:

1. Three of the windows that appear will be titled HueComp, SatComp, and ValComp. Each of these windows also has its own set of adjustable sliders for max and min values. All pixel values that fall within the range are displayed and appear as white. Adjust the sliders for each channel until the ball is almost entirely white but also minimize what shows up in the background. After adjustments are made, your window should look something like this:
![](https://github.com/fussmj/Basketball_Shot_Trainer_Spring_2022/blob/main/Wiki/Images/hue_sat_val.JPG)
