## Getting Started

Please follow the below steps to build ROS Noetic workspace on your laptop with Ubuntu 22.04:
1. Install Openpose on your laptop (see https://cmu-perceptual-computing-lab.github.io/openpose/web/html/doc/md_doc_installation_0_index.html) 
2. Open a terminal and git clone https://github.com/hmi-utwente/hmi_harmony_kuka_ido_ws to your desired location to build a ROS workspace.  
3. Make sure you are in the ***ros_noetic_base_2204/catkin_ws*** folder then run: `
cd /ros_noetic_base_2204/catkin_pkg && python3 setup.py install` `
cd /ros_noetic_base_2204/rospkg && python3 setup.py install` `
cd /ros_noetic_base_2204/catkin_ws` ` 
./src/catkin/bin/catkin_make install \
-DCMAKE_BUILD_TYPE=Release \
-DPYTHON_EXECUTABLE=/usr/bin/python3
`
4. Check **ros_openpose** package in **ros_noetic_base_2204/catkin_ws/src/ros_openpose** folder. Adjust the **run.launch** file such that it can find the Openpose models on your laptop, e.g. adjust the line: `  <arg name="openpose_args" value="--net_resolution -1x256 --model_folder /home/arjan/Desktop/openpose/models/"   />  ` . Be aware to set the net_resolution. In my case openpose with net resolution of -1x256 worked well. 
`

This builds the ROS workspace with catkin_make. For any issues with building the ROS Noetic workspace in Ubuntu 22.04, please see https://medium.com/@lukas_reisinger/building-ros-noetic-on-ubuntu-22-04-b3ca676c63e7 . 

Please follow the below steps to start the robot.
1. Switch the on/off button on the back of the base of the Kuka to start the system. To start the entertainment feature also, connect the cables at the front just above the base to start the second computer and sound system. 
2. Setup a static IP address and connect an ethernet cable with your laptop/pc by following the steps Cliff ten Berge mentioned. Note that, this should also work since the ethernet switch has been replaced  (Trendnet TI-G80). I, however, continuously used a workaround by letting the Kuka sending me a mail with its current ip address. For ssh connection, use username 'arjan' instead of 'eugeen' where cliff mention connecting with ssh, password is 'kuka'. After the first ssh connection it is possible to create your own account on the Kuka robot.    
3. Install the base battery app on your phone to monitor the status of the Liontron LifePO4 battery (25.4v) battery in the base (https://liontron.com/downloads/). 
![20240228_111306](https://github.com/ArjFaber/Harmony_UT/assets/145865339/6663c05d-19c7-495e-ab1f-7998f3ecef85)


## Create a bash script for your terminal.

For example, **ros_setup.sh** shown below, and type in a new terminal `nano ~/.bashrc`. Include the .sh file with source. 
```bash
# !/bin/bash

read -p "Do you want to use the Kuka iDo? (yes/no): " check
if [ "$check" = "yes" ]; then
    # Check if ROS_MASTER_URI is set
    if [ -z ${ROS_MASTER_URI+x} ]; then
        echo "ROS_MASTER_URI is not set."

        # Prompt for ROS computer's IP address
        read -p "Enter the ROS computer's IP address: " ROS_IP_ADDRESS

        # Set ROS_MASTER_URI
	

        # Prompt to connect via SSH
        read -p "Do you want to connect via SSH to the ROS computer? (yes/no): " CONNECT_VIA_SSH

        if [ "$CONNECT_VIA_SSH" = "yes" ]; then
            read -p "Enter your username for SSH: " SSH_USERNAME
            ssh ${SSH_USERNAME}@${ROS_IP_ADDRESS}
        fi
    else
        echo "ROS_MASTER_URI is already set."
    fi

    # Source the ROS setup file to ensure ROS commands work
    read -p "Do you want to source ROS1? (yes/no): " SOURCE_ROS1

    if [ "$SOURCE_ROS1" = "yes" ]; then
    	source /home/arjan/Desktop/ros_noetic_base_2204/catkin_ws/devel/setup.bash
        fi	
   read -p "Do you want to start ROS2? (yes/no): " SOURCE_ROS2
   if [ "$SOURCE_ROS2" = "yes" ]; then
    	source /home/arjan/Desktop/ros2_iron/install/setup.bash
   fi
   read -p "Do you want to start ROS1-bridge? (yes/no): " SOURCE_ROS2_bridge 
   if [ "$SOURCE_ROS2_bridge" = "yes" ]; then
    	source /home/arjan/Desktop/ros2_iron/install/setup.bash
    	ros2 run ros1_bridge dynamic_bridge
    	
        fi
   if grep -q "beta217" /etc/hosts; then
    	# Remove the IP address entry associated with the hostname
    	sudo sed -i "/beta217/d" /etc/hosts
    	echo "IP address entry associated with beta217 deleted from /etc/hosts"
	fi	
   echo ${ROS_IP_ADDRESS} "beta217" | sudo tee -a /etc/hosts > /dev/null
    # Optionally, you can also set up other ROS-related environment variables here
    # For example:
    # export ROS_HOSTNAME=$(hostname)
    
    
    # Optionally, you can source other setup files related to your workspace or packages
    
    # Change directory to your desired workspace or package directory
    # cd ~/your_workspace
    
    # Your additional commands or setup can go here
    
    # Now, the environment is set up for working with ROS
    export ROS_MASTER_URI="http://${ROS_IP_ADDRESS}:11311"
    export ROS_IP=$(hostname -I | awk '{print $1}')
    sudo ufw disable
    export LD_LIBRARY_PATH=/home/arjan/Desktop/openpose/build/caffe/lib/:$LD_LIBRARY_PATH

 
  
fi 
