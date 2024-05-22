Welcome to the technical documentation of the project for detecting ArUco markers and positioning objects. Below are detailed descriptions of the requirements, theoretical background, implementation, and project setup instructions.

***

# Functional Requirements

1. The system must detect ArUco markers on a specially prepared board.
2. The system must position needle tip based on the detected ArUco markers.
3. The system must operate in real-time.

***

# Theoretical Problem Description

### Introduction
ArUco markers are square codes that can be used for precise tracking of objects in 3D space. Using the OpenCV library, these markers can be identified in an image, and their position and orientation in space can be calculated.

### Markers position in world coordinate system
In this project, the detection involves five ArUco markers with IDs ranging from 0 to 4. These markers are arranged in a "+" shape, with a central marker (ID 0) and four surrounding markers (IDs 1 to 4). The ArUco markers are located in the project under the [https://github.com/weed478/vibronav/blob/master/markers/cross.png](markers/cross.png) path in a 1:1 scale.

### Board design
The printed markers are placed on a square board with a protrusion in the shape of a "+", intended to improve marker visibility in different board orientations. This board design leads to variations in the Z-coordinates of the markers' corners, and also causes differences in the perceived lengths of the x and y sides of the ArUco markers when viewed from above.

### Needle tip positioning
The board with markers is securely attached to the needle holder, and based on the detection of the board's position, we perform the positioning of the needle's tip.

***

# Algorithm Description

The main steps of the algorithm include:

1. **Marker Corner Generation**: The algorithm generates the coordinates of the marker corners relative to the markers' centers. The algorithm takes into account the differences in the side lengths of the markers due to the design of the board.

2. **Camera Initialization**: The camera parameters, including the camera matrix and distortion coefficients, are initialized. These parameters are essential for performing accurate pose estimation.

3. **Marker Detection and Tracking**: The algorithm continuously captures frames from the camera and detects ArUco markers using the `detectMarkers` function from the OpenCV ArUco module. Detected markers are drawn on the frame using the `drawDetectedMarkers` function.

4. **Pose Estimation**: For each detected marker, the algorithm performs pose estimation using the solvePnP function from OpenCV. This step calculates the rotation and translation vectors of the marker relative to the camera coordinate system.

5. **Visualization**: The algorithm visualizes the detected markers and their pose by drawing coordinate axes on the frame using the `drawFrameAxes` function.

6. **Command Line Arguments**: The algorithm accepts command-line arguments specifying parameters such as code size, board height, spacing between markers, board distance from the needle, and needle length. These arguments allow for customization of the algorithm's behavior based on the specific application requirements.

***

# Implementation Description

### Key functions

1. **generate_plus_obj_points**

```
def generate_plus_obj_points(code_size: int, plate_height: float, spacing: float, distance: float) -> np.ndarray:
    # Function implementation
```
This function generates the 3D coordinates of the corners of the ArUco markers relative to their centers, accounting for the physical configuration of the board.

2. **main**

```
def main(a, h, s, d, l):
    # Function implementation
```
This function captures video from a camera, detects ArUco markers, and computes the pose of the board. It also visualizes the detected markers and coordinate axes.

***

# Project Setup Instructions

1. Clone the Project:

Clone the repository: `git clone https://github.com/weed478/vibronav`

2. Install Dependencies:
* Python=3.11.8 
* opencv=4.7.0
* numpy=1.26.4
* argparse

`pip install python==3.11.8`

`pip install opencv-python==4.7.0 numpy==1.26.4 argparse`

3. Run Marker Detection:

To run the code, use the following command:

`python script_name.py <code_size> <plate_height> <spacing> <distance> <needle_length>`

Example: 

`python detect_aruco2.py 10 2 1 0 50`

4. Command Line Arguments

The `detect_aruco2.py` script accepts command line arguments without specific names, simply as numerical values.

Arguments should be passed as follows:
* The first argument represents the code size.
* The second argument represents the plate height.
* The third argument represents the spacing between ArUco markers.
* The fourth argument represents the plate distance from the needle.
* The fifth argument represents the needle length.
***

# Block Diagram

TODO


