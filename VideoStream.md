**class VideoStream:**

    Description - a camera object that continuously updates input from the camera in parallel with other system operations

    Methods:

        init - initializes class object
            args:
                resolution - a tuple representing the desired width and height of the image
                framerate - defines how often to read from the camera

            returns VideoStream class object

        start - enables the thread to start updating frames
            args:
                self

            returns self

        update - loops continuously to read from the camera and updates the current frame
            args:
                self

            returns None

        read - retrieves the most recently read frame from the camera
            args:
                self

            returns the current frame

        stop - interrupts the thread and releases the video stream
            args:
                self

            returns None




source [Adrian Rosebrock](https://www.pyimagesearch.com/2015/12/28/increasing-raspberry-pi-fps-with-python-and-opencv/)

