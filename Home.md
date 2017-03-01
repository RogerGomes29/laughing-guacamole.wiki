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
One of the first steps involved in establishing communication with the Jackal is to point to the ROS master running on the Jackal to run the nodes or any other program on the Jackal. Existing desktop ROS tools like RViz etc. to visualise the laser scan messages received and perceived by the ROS master node on the Jackal can also be used when the nodes execute on the Jackal. The Michigan Tech Jackals are registered on the MichiganTechOpen wireless network. They are reachable if you are on a Michigan Tech network (or connected via VPN). To connect to the jackal, an ssh to the jackal is performed. But before this is done, the etc/hosts file needs to be edited to have the IP address of the jackal. A remote-jacakl.sh shell script is run for connecting and communicating with Jackal for this purpose. This script basically bears the ROS _MASTER_URI and the ROS_IP config connection details.

###2. URDF model for SICK LMS 291 LIDAR
The SICK LMS 291 LIDAR was incorporated in this project by defining a URDF file that contained a definition of its geometry, mass and interial values. The laser mounting bracket on which the LIDAR was mounted was also defined. The laser mount's geometry was defined with the help of an .stl file that was referenced in the URDF file. In addition to this, joint were also defined in this file which specified which component is mounted on what relative to the front-mount on the jackal. The mass of the LIDAR was assumed to be uniform for the purpose of this project.

###3. SICK Toolbox wrapper for integrating SICK LMS 291 LIDAR
The SICK toolbox wrapper was used for initializing and integrating the SICK LMS 291 LIDAR. The jackal_lidar.launch file has the definition for invoking the toolbox wrapper with argument parameters of port and baud rate with which it should initialize its operation.

###4. Autonomous Mapping Routine
The autonomous mapping and navigation routine developed to map the 8th floor of the EERC at Michigan Tech leverages a lot of code that has been borrowed and reused with a lot of tweaking and modifications, initially developed by Group 2 for Project 3: Perception - Map building by the members - Derek Chopp, James Radwill and Akhil Kurup. Apart from having the main algorithm for obstacle avoidance and navigation, a lot of the code in this script involves the actual breakdown and initialization of the laser scan thresholds for the data read from the LIDAR. This is further used for main obstacle avoidance routine wherein if the jackal approaches head on towards an obstacle it rotates with an angular velocity until its path is free. Similarly, if the laser detects an obstacle on its either of the two sides it rotates the other way. The jackal, in addition to moving linearly with a random linear velocity, also has a random angular velocity associated to randomise the pattern in which it explores the map. This, in turn, enables exploration more efficiently by constantly changing the angle and providing a sweeping sort of an action for its path ahead, enabling it to explore every corner in its path. Handling for eliminating the jerky motion associated with the transition of random linear and angular velocity was also incorporated through a velocity smoothing functionality.


###5. SLAM gmapping for Map generation
While the exploration routine is being performed as described in the section above, a parallel invocation of the rosbag recording is also initiated from the same launch file. The recorded rosbag is saved once the autonomous mapping routine node's timer expires eventually killing the node. The recorded rosbag is played back using another launch file that also launches an instance of gmapping to reproduce the map using the /scan and /tf topics previously logged by the rosbag file. Therefore in this way, we are recreating the map through the recorded rosbag sequnce. The process of map development can also be visualised in real-time using Rviz when the offline playback to recreate the map using gmapping is performed. 

###6. Recreated Map using gmapping and rosbag playback for the 8th Floor EERCClick here to view 
![Map](https://github.com/RogerGomes29/laughing-guacamole/blob/master/8th_Floor_Mpa_EERC.JPG)
click [here](https://drive.google.com/file/d/0B11dKmq9KgdfaDNlWnVIWGc1ZU0/view?usp=sharing) to view the map

##Contributions and Division of Work
**Roger Gomes** 
- Development of the URDF File for LIDAR, LIDAR Mounting bracket definitions
- Development of scripts and playback of recorded rosbag and gmapping to reproduce the map
- Tweaking, modifications and calibration for mapping and navigation routine
- Integration Testing, debugging, Team Management, Task Distribution and Documentation

**Sabari Manohar**
- Initial development, modification, tweaking and calibration of thresholds for the autonomous navigation and mapping routine
- Development of velocity smoothing functionality to eliminate jerky movements
- Testing and debugging 

**Deep Doshi**
- SICK Toolbox wrapper integration
- Development of launch files for navigation and replay routines
- Integration Testing for map reproduction, rosbag recording and replay

##Challenges faced and lesson learned
Several problems were faced when going about with the execution of this project some of them are as listed below:
- The first and foremost challenge we faced was of connecting our local system with the Jackal Robot. We realised that while running ‘ssh’ remote_jackal.sh script using virtual machine we need to change ROS_IP from WAN to Ethernet to enable bridge connection from the host computer to the VM on which connection to the ROS_MASTER_URI was established.

- While incorporating the LIDAR definitions and the mounting bracket on the Jackal, problems with its orientation and scaling were faced which were eliminated by adjusting its coordinates relative to the robot.

- Another problem with URDF file was that when the xml definition for the URDF was malformed and loaded on the jackal it caused the rosmaster to crash and were unable to connect to jackal's rosmaster instance. Therefore, after making changes on the URDF we were using the URDF check utility available through the URDF tutorials before actually loading it on the jackal. 

- While performing the autonomous navigation, there were locations where the Michigan Tech wi-fi connections were spotty causing us to loose connections. In the cases where the launch file was launched through a normal terminal connection, there were problems with node terminations. Hence, screen command was used to launch a remote terminal in jackal itself for the node to run.

##Setting up the repository and workspace for configuring and running the project
 To run the project and to setup the repository perform the below mentioned steps.

1. First the repository will have to be cloned on your local machine using the following command
`git clone https://github.com/RogerGomes29/laughing-guacamole.git`

2. The remote ssh file will have to be then run for connecting with Jackal this is available in the cloned repo
`ssh rsestudent@jackal4`

3. Next, the repo will have to copied to jackal 4, also the SICK urdf file will have to be copied to the jackal 4's home/rsestudent/ directory. Copy of the repo can be done through scp from local to remote machine.

4. Once the SICK.urdf file is copied to the home/rsestudent directory, the jackal will need to be restarted for the URDF file to come to effect.

5. Once the jackal is restarted we can build the workspace by issuing the following command.
`cd <directory_name>/laughing-guacamole/catkin_ws/`
`catkin_make`
`source devel/setup.bash`

6. Once the jackal is setup at a desired location the mapping routine can begin by simply launching the launch issues by the following command
`roslaunch lab_5_floor_mapper jackal_lidar.launch`

7. To initate the rosbag playback and for the gmapping for map recreation execute the following command once the scanned.bag rosbag is copied from jackal to your local repo's `<your_directory/launghing-guacamole/catkin_ws/src/lab_5_floor_mapper/src/bags/>`
   `roslaunch lab_5_floor_mapper replay_map_creater.launch`

8. The map recreated using gmapping will be saved in `<your_directory/launghing-guacamole/catkin_ws/src/lab_5_floor_mapper/src/maps`