# Cube Pose Estimation Setup

Step by step guide to run a cube pose estimation node on ROS via a RealSense Intel D455 Depth Camera.

## ROS setup

### Importing the node in the catkin workspace
- Clone the repository 
 https://gitlab.ethz.ch/mr-instinctive-robot/cube_tracking_rospkg.git in the following path: 
`/home/username/catkin_ws/src/`


- Run the following command to build the package:
```shell
catkin build cube_tracking_rospkg
```


### Installing RealSense dependencies
- Follow the installation steps at the following link (under the section **Installing the packages**): https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md

- Once followed the previous steps, by running
```shell
realsense-viewer
```
a window should appear displaying the RGB and depth camera streams.

**NOTE**: You may need to enable the USB 3.0 compatibility on the VMWare Virtual Machine first, otherwise the virtual machine is not able to recognize the RealSense camera.


## Installing requirements for the OpenCV module
- Install the following packages:
```shell
pip install opencv-python==4.2.0.32
```
(that is the compatible version with python2)

```shell
pip install opencv-contrib-python
```

```shell
pip install pyrealsense2
```

```shell
pip install scipy
```


# Running the  ROS node
To run the ROS cube tracking node, run the following commands.

Terminal 1:
```shell
roscore
```
Terminal 2:

```shell
rosrun cube_tracking_rospkg publisher_cube_position.py 
```

Terminal 3 (i.e. to display the pose of cube 1):
```shell
rostopic echo /publisher_cube_position/cube1_pose
```


After changing the ROS IP address (`echo $ROS_IP`) on Unity and building the project, you should also run the following to instantiate the TCP connection:

```shell
roslaunch ros_tcp_endpoint endpoint.launch
```

