CSc 8830: Computer Vision
Assignment 7 — Stereo-Based Object Measurement, Stereo Theory, Pose & Hand Tracking
1. Assignment Description

This assignment is divided into three key components:

Estimating real-world object dimensions using calibrated stereo vision

Performing manual mathematical derivations for uncalibrated stereo vision

Implementing real-time human pose estimation and hand tracking using MediaPipe or OpenPose

The purpose of this assignment is to apply foundational computer vision methods to perform accurate physical measurements, visualize results, and clearly document all mathematical derivations in a professional report.

2. Methodology and Implementation Steps
A. Object Size Measurement Using Calibrated Stereo

Begin by capturing or gathering stereo image pairs of a chosen object from multiple viewpoints. Perform camera calibration using a checkerboard or a known reference pattern to determine intrinsic and extrinsic camera parameters. After calibration, apply stereo rectification so that corresponding points lie on the same horizontal lines.

Generate a disparity map from the rectified stereo images and use it to compute the depth (Z-coordinate) of object points. Extract the object boundary using classical computer vision techniques such as edge detection or contour extraction. Based on the object shape, estimate its physical dimensions as follows:

Rectangular objects: width and height (or length)

Circular objects: diameter

Irregular or polygonal objects: lengths of all visible edges

All measurements must be clearly labeled and displayed directly on the images. Additionally, you must provide handwritten derivations for every measurement formula used. Typed equations are not acceptable for this part.

B. Uncalibrated Stereo: Mathematical Derivation

Next, derive the complete procedure for estimating object size using uncalibrated stereo vision. Utilize concepts from epipolar geometry to establish correspondences between image pairs and derive the Fundamental Matrix. Demonstrate how 3D scene structure can be recovered up to an unknown scale factor.

Formulate relationships that allow you to convert 2D image measurements into 3D object dimensions using appropriate scale assumptions or reference constraints. Provide step-by-step worked examples that clearly demonstrate the calculations. All formulas, diagrams, and numerical work must be included as scanned handwritten pages at the end of the final report.

C. Real-Time Pose Estimation and Hand Tracking

Use MediaPipe or OpenPose to perform real-time detection of human pose landmarks and hand joints from live video or recorded footage. Overlay the detected keypoints on the video in real time.

All extracted keypoint data must be saved to a CSV file with the following fields:

Frame number

Timestamp

Keypoint category (pose or hand)

Keypoint ID

X coordinate

Y coordinate

Z coordinate (if available)

Confidence score

In your report, clearly explain the meaning of each column. As an optional enhancement, you may visualize joint movement trajectories over time.

ABOUT DATA

This dataset is a time series recording of a human pose estimation system, where each row describes the tracked positions of two key body joints (nose and right wrist) at a specific moment in time. The system does not classify the pose; it only detects and records joint locations frame by frame. The CSV format is used so that these numeric outputs can be visualized later in plots, animations, or other analysis tools.

File description
This CSV file stores the output of the pose estimation algorithm for a single experiment or video sequence. Each line corresponds to one processed video frame, and each column is a specific measurement extracted from that frame. The values are stored as floating‑point numbers to capture sub‑pixel precision when needed.

timestamp column
The timestamp column records the capture time of each frame in seconds since a reference starting point (for example, Unix epoch time or the start of the recording). The values increase monotonically, showing the temporal order of the frames and allowing the motion of the subject to be related to real time. The time differences between consecutive rows can be used to estimate the frame rate and to analyze how fast the joints move.

nose_x and nose_y columns
The nose_x and nose_y columns describe the horizontal and vertical position of the nose joint in the image at each timestamp. These coordinates are typically normalized to the range 0–1 with respect to the image width and height, so 0 represents one edge of the frame and 1 represents the opposite edge. A sequence of these coordinates over time shows how the person’s head moves across the image, both left–right (nose_x) and up–down (nose_y).

right_wrist_x and right_wrist_y columns
The right_wrist_x and right_wrist_y columns describe the horizontal and vertical position of the right wrist joint in the same normalized image coordinate system. Changes in these values over time indicate how the right arm moves, such as raising or lowering the hand or moving it sideways. Larger changes in the wrist coordinates compared to the nose coordinates often correspond to arm gestures while the head stays relatively stable.

Visual output requirement
For the visual output, the same joint coordinates are used to draw keypoints and possibly connecting skeleton lines on top of each video frame or on a blank canvas. In each frame, a marker is rendered at the (nose_x, nose_y) and (right_wrist_x, right_wrist_y) positions, showing where the algorithm believes the joints are located. When played back as a sequence, these overlaid frames visually demonstrate the motion captured by the pose estimation, even though no classification label such as “waving” or “standing” is assigned.

