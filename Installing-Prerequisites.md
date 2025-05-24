### 1. Install ROS2 Iron
Follow the [official guide to install ROS2 Iron](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html).

### 2. Install additional ROS2 packages
```bash
sudo apt-get install ros-iron-tf2 ros-iron-tf2-geometry-msgs
sudo apt install ros-iron-xacro
```

### 3. Install MAVROS
```bash
# Install MAVROS packages
sudo apt-get install ros-iron-mavros ros-iron-mavros-extras

# Install GeographicLib datasets
wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh
sudo bash ./install_geographiclib_datasets.sh
```

### 4. Installing librealsense 2.53.1