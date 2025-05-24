# Preflight Checks
### 1. Ensure that both batteries have sufficient charge and are plugged in correctly
### 2. Make sure nothing is blocking the propellers
### 3. Use zipties to strap in any loose cables

# Connecting the batteries
Connect the connectors as shown in the images.

### Jetson battery

![Small_battery](https://github.com/user-attachments/assets/b3d960f4-2ba9-4475-8668-237da9eddf37)

### Motors and Pixhawk battery

![Big_battery](https://github.com/user-attachments/assets/a359fbeb-8750-4c4c-a5df-cb7d40b0f7ee)


# Connecting the RC controller

<img src="https://github.com/user-attachments/assets/28bf200b-8d2c-405b-b43e-8620dbe27b81" width="379" height="468">


### 1. Turn on the Spektrum DXe controller by sliding the middle switch up
### 2. If RC receiver (Holybro SiK Telemetry Radio) light (orange) on the drone is flashing rapidly, the controller needs rebinding.
  - Rebind by holding the “bind” button while turning on the controller. Keep holding the bind button until the RC receiver stops flashing. 
### 3. Turn off kill switches
- Flap -> 1
- Rate -> Lo
- Motor/Thro -> Arm

# Arming the drone
### Manual control
- Use [QGroundControl](https://qgroundcontrol.com/) manual control. Connect the Holybro SiK Telemetry Radio to your ground control computer and launch the program. 

### Autonomous flight
- Use offboard control script in this repo for autonomous flight. This will arm the drone and command the drone to hover. 
```bash
ros2 run spark_softdrone offboard_control_srv
```