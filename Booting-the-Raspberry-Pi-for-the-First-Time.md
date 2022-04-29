## Booting the Raspberry Pi for the First Time

1. Typically, the camera modules come with a ribbon cable already attached to the camera. If not, then simply pull the tab on the camera module. Now insert one end of the ribbon cable into the connector. Ensure that the cable is in the correct orientation. In this case, the shiny side of the ribbon cable should be facing in the same direction that the camera faces. 
2. Do the same thing with the camera module connection on the raspberry pi. Note that there are two connectors on the pi that look like they could be for the camera module. They are labeled on the board and the one you are looking for is located toward the center of the board, right next to one of the micro HDMI ports. Again, ensure the orientation is correct when inserting the cable. The shiny side of the cable should be facing toward the micro HDMI port.
3. Install the board into the protective case and secure the camera in place. Follow guidance provided and install heatsinks where indicated, if applicable.
4. Insert the micro SD card with the operating system into the pi's SD card slot.
5. Connect your mouse, keyboard, and monitor to the pi. You are now ready to boot the pi for the first time. 
6. Supply power to the pi via the USB-C port.
7. Follow the instruction on screen to set up the user profile.
8. Now we want to check for software updates, so open a terminal. There should be a shortcut already at the top of the screen. Run the following command
    * sudo apt-get update
9. If there are updates to install, run the next command:
    * sudo apt-get upgrade



