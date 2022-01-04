# Robot Setup Instructions

If you are using a linux computer you can skip these steps and proceed to the Basic Install Section.

## Virtual machine
- Download Ubuntu 18 from here: https://releases.ubuntu.com/18.04/ubuntu-18.04.6-desktop-amd64.iso

- Make a request on the itshop (https://itshop.ethz.ch/EndUser/ServiceCatalog) for the VMware Academic Program. Once the request was accepted naviagte over to https://e5.onthehub.com/WebStore/Welcome.aspx?ws=7dc259a3-7c6c-e111-a407-f04da23e67f6 and login in the top right corner. 

- From the list of products select the VMware Workstation 16.0 and add it to your cart. Then proceed to checkout and download it. Copy the Serial Number that it displayed at the end - this is the license key.

- Install vmware workstation by clicking the ```.exe``` and following the install instructions then open it.

- Select ```Create a new virtual machine```-> ```Typical``` -> ```Installer Disk Image File``` (select the ubuntu .iso you just downloaded)
- Set up the machine as you like, but choose at least ```40GB``` of space to be safe, on the last page click ```Customize Hardware```, navigate to ```Network Adapter``` and choose ```Bridged: Connect directly to the physical network``` and tick the option ```Replicate physical network connection state```
- Then click on ```Close``` and ```Finish``` and let vmware set up your virtual machine.

## Basic Install / Setup
Set up yout linux environment, for this get basic dependencies:

```shell
sudo apt update
sudo apt install build-essential git xclip
```

Now is a good time to set up your git. First enter your information. Replace <Your_name> and <Your_Email> with your git credentials.

```shell
git config --global user.name "<Your_name>"
git config --global user.email "<Your_Email>"
```

Then create a ssh keypair with <Your_Email> to establish a connection to github and gitlab.

```shell
ssh-keygen -t ed25519 -C "<Your_Email>"
```

Accept the default location and enter an optional passphrase that you will have to enter everytime you authorize a new ssh connection.

Now copy the public key:

```shell
xclip -sel clip < ~/.ssh/id_ed25519.pub
```

Go to https://gitlab.ethz.ch/-/profile/keys and paste the copied key into the Key text box, the title corresponds to the computer that you are using - then press Add key.

Go to https://github.com/settings/keys and add your key there too.

Now you can get the setup scripts from our unity_ros_setup repo by cloning them to your home folder (or wherever you prefer):
```shell
cd
git clone git@gitlab.ethz.ch:mr-instinctive-robot/unity_ros_setup.git
```
Now run the install script that will download ROS Melodic and set up your system and catkin workspace for you:

```shell
cd unity_ros_setup
./1_base_setup.sh
```

- At this point you can test if everything worked correctly by opening a new terminal in ubuntu (should source your ros workspace) and typing rviz which should bring up a graphical ros program.

## Interbotix Setup

Install the required packages to simulate and control the robot arm with an adaptation of their install script modified to fit our needs:

```shell
cd unity_ros_setup
./2_interbotix_setup.sh
```

We found that it changing the default kinematics solver to the trac-ik-kinematics solver achieved better results, to change the solver:

1. Navigate to and open the file: in ```~\catkin_ws\src\interbotix_ros_manipulators\interbotix_ros_xsarms\interbotix_xsarm_moveit\config\kinematics.yaml```
2. Change the content to the following

```xml
# position-only-ik and orientation-only-ik don't work unless position_only_ik
# is set to true for the KDL and trac_ik plugins

# interbotix_arm:
#   kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
#   kinematics_solver_search_resolution: 0.005
#   kinematics_solver_timeout: 0.005
#   position_only_ik: true

interbotix_arm:
  kinematics_solver: trac_ik_kinematics_plugin/TRAC_IKKinematicsPlugin
  kinematics_solver_timeout: 0.005
  solve_type: Speed
  position_only_ik: true

# Position-only-ik and orientation-only-ik work automatically for the LMA plugin

# interbotix_arm:
#   kinematics_solver: lma_kinematics_plugin/LMAKinematicsPlugin
#   kinematics_solver_search_resolution: 0.005
#   kinematics_solver_timeout: 0.005
```

Finally clone this repository with our custom adaptation of the joystick controller into your catkin_ws/src folder, and build it:

```shell
cd ~/catkin_ws/src
git clone git@gitlab.ethz.ch:mr-instinctive-robot/mr-instinctive-robot-control.git
catkin build interbotix_hand_joy
source ~/catkin_ws/devel/setup.bash
```

## Setup TCP connector
Run the script ```3_ros_unity_integration.sh```. This will clone and build the ROS-TCP-Endpoint Repository.

-  To enable this connection we need to set our ROS_IP and ROS_TCP_PORT parameters, which are read from the file ```src/ros_tcp_endpoint/config/params.yaml```. Your ROS_IP may be added to the config via the following command:

```shell
echo "ROS_IP: $ROS_IP" > ~/catkin_ws/src/ROS-TCP-Endpoint/config/params.yaml
```
> Note: You may need to modify this file if the IP address of your ROS machine changes. 

To avoid doing this every time the, I added the following two lines to the ```/usr/home/.bashrc``` 

```shell
string="ROS_IP: $ROS_IP"
sed -i "1s/.*/$string/" ~/catkin_ws/src/ROS-TCP-Endpoint/config/params.yaml
```

> Note: If possible, try to get a static IP for your machine, as changing its IP address also requires rebuilding the Unity Code with the new IP address.