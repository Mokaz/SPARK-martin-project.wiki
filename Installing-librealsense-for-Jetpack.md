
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