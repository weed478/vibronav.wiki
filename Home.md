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
In this project, the detection involves five ArUco markers with IDs ranging from 0 to 4. These markers are arranged in a "+" shape, with a central marker (ID 0) and four surrounding markers (IDs 1 to 4). The ArUco markers are located in the project under the [markers/cross.png](https://github.com/weed478/vibronav/blob/master/markers/cross.png) path in a 1:1 scale.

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

4. **Pose Estimation**: For each detected marker, the algorithm performs pose estimation using the `solvePnP` function from OpenCV. This step calculates the rotation and translation vectors of the marker relative to the camera coordinate system.

5. **Visualization**: The algorithm visualizes the detected markers and their pose by drawing coordinate axes on the frame using the `drawFrameAxes` function.

6. **Command Line Arguments**: The algorithm accepts command-line arguments specifying parameters such as code size, board height, spacing between markers, board distance from the needle, and needle length. These arguments allow for customization of the algorithm's behavior based on the specific application requirements.

***
# Block Diagram

This section contains a function call diagram, illustrating the structure of function calls within the program, where each arrow signifies that one function calls another.

[[https://github.com/weed478/vibronav/blob/master/images/function_call_diagram.png|alt=function_call_diagram]]

***

# Implementation Description

This section outlines the core functions used in the `detect_aruco2.py` script, providing a clear understanding of their purpose, input parameters, and expected outputs.

### Key functions

1. **main**

Arguments:

* code_side_length (int): The length of the side of the marker code.
* board_height (float): The height of the board's protrusion.
* spacing (float): The spacing between markers.
* distance (float): The distance from the board to the needle.
* needle_length (float): The length of the needle.

Description: 

This function captures video from a camera, detects ArUco markers, and computes the pose of the board (camera coordinate system). It also visualizes the detected markers and coordinate axes.

2. **generate_plus_obj_points**

Parameters:

* code_side_length (int): The side length of the code marker.
* board_height (float): The height of the board protrusion on which markers are placed.
* spacing (float): The spacing between the ArUco markers.
* distance (float): The distance from the board edge to the needle base.

Returns:

* np.ndarray: An array containing the coordinates of the corners of the markers.

Description:

This function calculates and returns the 3D coordinates (world coordinate system) of the corners of the ArUco markers relative to their centers, accounting for the physical configuration of the board. 

3. **calculate_needle_base_distance**

Parameters:

* code_side_length (int): The length of the code side.
* spacing (float): The spacing between markers.
* coef (float): The scaling coefficient.
* distance (float): The distance from the board edge to the needle base.

Returns:

* float: The calculated distance from the center of the central marker to the needle base.

Description:

This function computes the distance from the center of the central marker to the needle base, considering the marker side length, spacing, scaling coefficient, and distance from the board edge to the needle base. If the input distance is zero, it returns zero; otherwise, it sums the distance from the central marker to the board edge with the distance from the board edge to the needle base.

4. **get_marker_center_positions**

Parameters:

* code_side_length (float): The length of the code side.
* spacing (float): The spacing between markers.
* coef (float): The scaling coefficient.

Returns:

* list: A list containing tuples representing the positions of markers centers.
        Each tuple contains two elements (x, y) representing the coordinates of
        a marker center. 

Description:

This function calculates and returns the positions of the centers of markers arranged in a '+' shape, based on the marker side length, spacing, and a scaling coefficient.

5. **get_marker_corners_heights**

Parameters:

* board_height (float): The height of the protrusion of board.

Returns:

* list: A list containing tuples representing the heights of marker corners.
        Each tuple contains four elements corresponding to the heights of the
        four corners of a marker. The order of heights in each tuple is (z0, z1, z2, z3).

Description:

This function returns a list of tuples, where each tuple represents the heights of the four corners of a marker, following the order (z0, z1, z2, z3) for the top-left, top-right, bottom-right, and bottom-left corners, respectively.

6. **generate_markers_corners_coordinates**

Parameters:
* points (list): A list to append the generated corner coordinates.
* x (float): The x-coordinate of the marker center.
* y (float): The y-coordinate of the marker center.
* z_values (tuple): A tuple containing the z-coordinates for the four corners of the marker (z0, z1, z2, z3).
* offset_x (float): The offset to apply along the x-axis for the corner coordinates.
* offset_y (float): The offset to apply along the y-axis for the corner coordinates.

Description:

This function constructs the coordinates of marker corners relative to their respective centers, incorporating offsets along the x and y axes.

***

# Project Setup Instructions

1. **Clone the Project**

Clone the repository: `git clone https://github.com/weed478/vibronav`

2. **Install Dependencies**

* Python=3.11.8 
* opencv=4.7.0
* numpy=1.26.4
* argparse

`pip install python==3.11.8`

`pip install opencv-python==4.7.0 numpy==1.26.4 argparse`

3. **Run Marker Detection**

To run the code, use the following command:

`py detect_aruco2.py -c <camera index> -a <code_side_length> -b <board_height> -s <spacing> -d <distance> -l <needle_length>`

Example: 

`py detect_aruco2.py -a 10 -b 2 -s 1 -d 0 -l 50`

Alternatively, you can run the script with the default parameters by omitting the arguments:

`py detect_aruco2.py`

The default parameters are:

* Camera index: 0
* Marker side length: 10
* Board protrusion height: 5
* Spacing between ArUco markers: 1
* Board distance from the needle: 0
* Needle length: 50

To stop the script, press the 'q' key on your keyboard.

4. **Command Line Arguments**

The `detect_aruco2.py` script accepts the following command-line arguments:

* -c (--camera): Camera index.
* -a (--code_side_length): Length of the side of the ArUco marker.
* -b (--board_height): Height of the board's protrusion.
* -s (--spacing): Spacing between the ArUco markers.
* -d (--distance): Distance from the board edge to the needle base.
* -l (--needle_length): Length of the needle.



