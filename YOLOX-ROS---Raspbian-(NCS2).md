Running YOLOX on Raspberry Pi4 + Intel(R) Neural Compute Stick2 (NCS2) tutorial.


![image](https://user-images.githubusercontent.com/67567093/157687734-fe37fbba-fce1-413f-8349-14675d85b1f5.png)

## Overview

Raspberry Pi is a British-born computer created for use in education. It is one of the most well-known computers for embedded applications due to its small size and low cost. While it is not easy for students to integrate deep learning into a robot, they can easily experience YOLOX-ROS by simply adding a Raspberry Pi and a little hardware. This section briefly describes the dependencies and how they are constructed.

## Requirements

### Hardware :strawberry: 

- Raspberry Pi4 Model B (RAM >= 2GB)
- Neural Compute Stick 2 (EOL Soon... :( )
- Web Camera

- Computer with Intel CPU (Optional)

### Software :penguin: 

- [Raspberry Pi OS Bullseye](https://www.raspberrypi.com/software)
- [ROS2-Galactic](https://github.com/Ar-Ray-code/rpi-bullseye-ros2)
- [OpenVINO Runtime (2021.4)](https://docs.openvino.ai/latest/openvino_docs_install_guides_installing_openvino_raspbian.html)

## Setup

### 1. Setup Raspberry Pi OS [Read official setup page](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up)
### 2. Install Ar-Ray's ROS2-Galactic ([GitHub](https://github.com/Ar-Ray-code/rpi-bullseye-ros2))

```bash
curl -s https://raw.githubusercontent.com/Ar-Ray-code/rpi-bullseye-ros2/main/install.bash | bash
# > enter your password
```

If you want to chech ROS2 is installed, please run following command.

```bash
source /opt/ros/galactic/setup.bash
ros2 launch demo_nodes_cpp talker_listener.launch.py
# > [INFO] [launch]: All log files can be found below /home/ubuntu/.ros/log/2022-03-11-00-20-07-941897-ubuntu-laptop-801149
# > [INFO] [launch]: Default logging verbosity is set to INFO
# > [INFO] [talker-1]: process started with pid [801155]
# > [INFO] [listener-2]: process started with pid [801157]
# > [talker-1] [INFO] [1646925609.177178675] [talker]: Publishing: 'Hello World: 1'
# > [listener-2] [INFO] [1646925609.177956042] [listener]: I heard: [Hello World: 1]
# > [talker-1] [INFO] [1646925610.177101792] [talker]: Publishing: 'Hello World: 2'
# > [listener-2] [INFO] [1646925610.177643041] [listener]: I heard: [Hello World: 2]
```

> The installation script is subject to change, so check [GitHub](https://github.com/Ar-Ray-code/rpi-bullseye-ros2) for installation instructions.

### 3. Install [OpenVINO-Runtime for Raspberry pi](https://docs.openvino.ai/latest/openvino_docs_install_guides_installing_openvino_raspbian.html)

Run the following command.

> You can also get OpenVINO-Runtime for Raspberry pi directly to click [this link](https://storage.openvinotoolkit.org/repositories/openvino/packages/2021.4/l_openvino_toolkit_runtime_raspbian_p_2021.4.582.tgz).

```bash
wget https://storage.openvinotoolkit.org/repositories/openvino/packages/2021.4/l_openvino_toolkit_runtime_raspbian_p_2021.4.582.tgz
sudo mkdir -p /opt/intel/openvino
sudo tar -xf l_openvino_toolkit_runtime_raspbian_p_2021.4.582.tgz --strip 1 -C /opt/intel/openvino
source /opt/intel/openvino/bin/setupvars.sh
sudo usermod -a -G users "$(whoami)"
sudo reboot
# Login
sh /opt/intel/openvino/install_dependencies/install_NCS_udev_rules.sh 
source /opt/intel/openvino/bin/setupvars.sh
# > [setupvars.sh] WARNING: Can not find OpenVINO Python module for python3.9 by path /opt/intel/openvino/python/python3.9
# > [setupvars.sh] WARNING: OpenVINO Python environment does not set properly
# > [setupvars.sh] OpenVINO environment initialized
```

Python-related warnings will appear, but you can ignore.

### 4. Download YOLOX-ROS

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/ros-perception/image_common.git -b galactic
git clone https://gitlab.com/boldhearts/ros2_v4l2_camera.git -b foxy
git clone https://github.com/ros-perception/vision_opencv.git -b ros2
git clone https://github.com/Ar-Ray-code/YOLOX-ROS.git --recursive
```

### 5. Download yolox_tiny.xml and yolox_tiny.bin file for yolox-tiny

```bash
wget -P ~/ros2_ws/src/YOLOX-ROS/weights/openvino https://github.com/Ar-Ray-code/YOLOX-ROS/releases/download/v0.2.0/yolox_tiny.bin
wget -P ~/ros2_ws/src/YOLOX-ROS/weights/openvino https://github.com/Ar-Ray-code/YOLOX-ROS/releases/download/v0.2.0/yolox_tiny.xml
```

### 6. Change yaml

Open [tiny_openvino.yaml](https://github.com/Ar-Ray-code/YOLOX-ROS/blob/main/yolox_ros_cpp/yolox_ros_cpp/param/tiny_openvino.yaml) and change `device: CPU` to `device: MYRIAD`.

### 6. Build

```bash
cd ~/ros2_ws
colcon build --symlink-install --cmake-args -DYOLOX_USE_TENSORRT=OFF -DYOLOX_USE_OPENVINO=ON
```

### 7. launch

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch yolox_ros_cpp yolox_openvino.launch.py
```