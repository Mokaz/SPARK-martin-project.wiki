
# 2. Get the SDK
git clone https://github.com/IntelRealSense/librealsense.git
cd librealsense
mkdir build && cd build

# 3. Configure for RSUSB
cmake .. -DCMAKE_BUILD_TYPE=Release \
         -DFORCE_RSUSB_BACKEND=ON \
         -DBUILD_GRAPHICAL_EXAMPLES=ON \
         -DBUILD_EXAMPLES=ON

# 4. Compile and install
make -j$(nproc)
sudo make install

# 5. Add the udev rule that lets non-root apps access the camera
sudo cp ../config/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger

# REALSENSE ROS WRAPPER STUFF
6. realsense ros build 4.54.1 download and put in src
# a) Top-level CMakeLists
sed -i 's/find_package(realsense2 .*)/find_package(realsense2 2.53.1 REQUIRED)/' CMakeLists.txt

In rs_launch.py add
{'name': 'base_frame_id',                'default': 'link', 'description': 'Defines the frame_id all static transformations refers to.'},