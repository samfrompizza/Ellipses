# Ellipse Detection in Noisy Images

A classical computer vision experiment on synthetic 32 × 400 range–velocity images. The task is to localize faint objects against background noise of comparable intensity.

The [notebook](ellipses.ipynb) generates test scenes, applies median and morphological filtering, fits ellipses to the remaining contours with OpenCV, and evaluates the detections against the generated objects.

![Example of two detections in a synthetic scene](results/normal_noise_level/2_elps_good/untitled.png)

The [results](results) include both successful and failed detections at multiple noise levels.
