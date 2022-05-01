## _keypoints_and_edges_for_display

Returns high confidence keypoints and edges for visualization.

  Args:

    keypoints_with_scores: A numpy array with shape [1, 1, 17, 3] representing

      the keypoint coordinates and scores returned from the MoveNet model.

    height: height of the image in pixels.

    width: width of the image in pixels.

    keypoint_threshold: minimum confidence score for a keypoint to be

      visualized.

  Returns:

    A (keypoints_xy, edges_xy, edge_colors) containing:

      * the coordinates of all keypoints of all detected entities;

      * the coordinates of all skeleton edges of all detected entities;

      * the colors in which the edges should be plotted.



source - [Tensorflow](https://www.tensorflow.org/hub/tutorials/movenet)