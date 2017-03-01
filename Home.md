# EE 5900: Introduction to Robotics
## Project 5: Working with the Jackal
### Team Members
[Roger Gomes](https://github.com/RogerGomes29) (Team Lead)  
[Sabari Manohar](https://github.com/sManohar201)  
[Deep Doshi](https://github.com/delvingdeep)  

## Introduction  
The code in this repository represents the work that has been accomplished as a part of the EE5900: Introduction to Robotics course's Lab 5: Working with the Jackal. The overall objective of this project are as listed below:
- Applying and leveraging the concepts learned from previous projects which heavily involved simulation of ClearPath Jackal in the Gazebo environment for exploring and mapping different worlds.

- Apply these concepts learned on the real world robotic platform - Clear Path Jackal equipped with SICK LMS 291 LIDAR. 
 
The action items that were primarily accomplished for this project and which are available in this repository are as listed below:

- Development of a URDF model for the LMS SICK 291 LIDAR that includes an approximation for the mass for the LIDAR, its inertial values and also defining and integrating the laser mount on which the LIDAR is mounted. In addition to this, for the laser mount, the physical dimension and other geometric properties were imported through the Lidar-Mount.stl file provided.

- As a part of interfacing and reading the SICK LMS 291 LIDAR, the tf frame to be referenced for publishing the Laser scan data messages on the /scan topic was configured in conjunction with the sicktool-box wrapper that is required to be initialized during the process with an appropriate port and baud rate to be used for this purpose. 

- Developed, configured and calibrated an autonomous mapping routine, by leveraging and reusing code developed from previous projects and groups, to map the 8th floor of the Electrical Energy and Resource Center (EERC) as quickly as possible by avoiding any potential obstacles using the LIDAR scan messages. The routine performs a random walk to scan the entire floor while simultaneously using rosbag to record the /scan and /tf messages which are later played back for map generation.

- Developed a launch file and a python script, again, leveraging work from previous projects and groups to play back the recorded rosbag file and in parallel launch the SLAM gmapping routine through the same launch file to playback the /scan and /tf topics and save the generated map to an appropriate directory.

##  Strategy for Implementation and Approach 
###1. Establishing Communication with Clearpath Jackal
One of the first steps involved in establishing communication with the Jackal, is to point to the ROS master running on the Jackal to run the existing desktop ROS tools like RViz to visualize the laser scan messages received and perceived by the ROS master node on the Jackal. This is done by performing an ssh to the jacakl. But before this is done, the etc/hosts file needs to be edited to have the IP address of the jackal. A remote-jacakl.sh shell script is also run.  

###2. URDF model for SICK LMS 291 LIDAR

###3. SICK Toolbox wrapper for integrating SICK LMS 291 LIDAR

###4. Autonomous Mapping Routine

###5. SLAM gmapping for Map generation

##Contributions and Division of Work

##Challenges faced and lesson learned

##Setting up the repository and workspace for configuring and running the project

