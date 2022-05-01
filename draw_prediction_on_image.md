### draw_prediction_on_image

Draws the keypoint predictions on image.

  Args:

    image: A numpy array with shape [height, width, channel] representing the
      pixel values of the input image.

    keypoints_with_scores: A numpy array with shape [1, 1, 17, 3] representing
      the keypoint coordinates and scores returned from the MoveNet model.

    crop_region: A dictionary that defines the coordinates of the bounding box
      of the crop region in normalized coordinates (see the init_crop_region
      function below for more detail). If provided, this function will also
      draw the bounding box on the image.

    output_image_height: An integer indicating the height of the output image.
      Note that the image aspect ratio will be the same as the input image.

  Returns:

    A numpy array with shape [out_height, out_width, channel] representing the
    image overlaid with keypoint predictions.



source - [Tensorflow](https://www.tensorflow.org/hub/tutorials/movenet)