# Intel Realsense

Our drone uses an Intel Realsense D415 depth camera for vision-based tasks. The camera is mounted to the front of the drone, and is connected via USB to the Raspberry Pi, where we use the Intel Realsense SDK to process image data. This page details what we did to establish the Realsense-Pi pipeline.

## Installing the SDK

### Ubuntu (x86)

Installing on Ubuntu x86 is relatively straightforward. Other dependencies are likely needed, but those can be installed with simple `pip3` terminal commands.

Run the following terminal commands to install librealsense

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key F6E65AC044F831AC80A06380C8B3A55A6F3EFCDE || sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-key F6E65AC044F831AC80A06380C8B3A55A6F3EFCDE
sudo add-apt-repository "deb https://librealsense.intel.com/Debian/apt-repo $(lsb_release -cs) main" -u
sudo apt-get install librealsense2-dkms
sudo apt-get install librealsense2-utils
```

To open the Realsense GUI, run `realsense-viewer`.

Install pyrealsense2 (the Python wrapper for librealsense): `pip3 install pyrealsense2`.

Install opencv: `pip3 install opencv-python`

### Ubuntu (aarch64) - Raspberry Pi

Follow the steps in this [guide](https://github.com/IntelRealSense/librealsense/blob/c94410a420b74e5fb6a414bd12215c05ddd82b69/doc/installation.md) to install the SDK and Python wrapper from source. Be sure to run the scripts to set Realsense permissions and the relevant patches. 

Here is a non-exhaustive list of packages we found necessary for installation:
```
sudo apt install cmake git build-essential pkg-config
sudo apt install libglfw3 libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev
sudo apt install python3.8-dev
sudo apt install openssl libssl-dev
sudo apt install libusb-1.0-0-dev
sudo apt install libcurl4 libcurl4-openssl-dev
sudo apt install libxcursor1 libxcursor-dev
sudo apt install libudev-dev libgtk-3-dev 
```

When running Cmake, use `cmake ../ -DFORCE_RSUSB_BACKEND=true -DCMAKE_BUILD_TYPE=release -DBUILD_PYTHON_BINDINGS=true` For a full list of cmake options see the [Intel documentation](https://dev.intelrealsense.com/docs/build-configuration). 

When running `make`, using the flag `make -j4` may cause the Raspberry Pi to crash.

To use pyrealsense2, copy the `.so` files found in `librealsense/build/wrappers/python` next to the Python script you want to run. Or copy them to `/usr/lib/python3/dist-packages`.

Troubleshooting for `cmake` step:

`No CMAKE_CXX_COMPILER`: Running `sudo apt-get install build-essential` should solve the problem.

`Python config failure`: Try removing the Cmake cache with `rm CMakeCacheText.txt` Otherwise, the issue is probably with the python interpreter. Use the option `-DPYTHON_EXECUTABLE=(path of python interpreter)`. Python 3.8 has been verified to work.

## Depth Image Processing


