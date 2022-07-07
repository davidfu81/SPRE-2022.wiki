Back to David and John SPRE 2022 [homepage](https://github.com/irom-lab/wiki/wiki/David-and-John's-SPRE-2022-Project)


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


First install Ubuntu 20.04 on the Raspberry Pi:

* Format an SD card using MS-DOS/FAT32 formatting option using Disk Utility. Flash the card with Ubuntu Server 20.04 LTS (64 bit) using the Raspberry Pi Imager.

* Follow the steps in this [guide](https://linuxhint.com/install-ubuntu-desktop-20-04-lts-on-raspberry-pi-4/). Ignore the section on flashing to the SD Card and start from "Powering on the Rasperry Pi 4". To connect to Princeton's servicenet, use `GROUP=sudo`, `ssid=servicenet`, and `key_mgmt=NONE`. Do not provide a `psk` option. You may need to reinitialize `wpa_supplicant.conf` after rebooting and before installing ubuntu desktop.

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

## Camera Properties
The depth camera has a few properties that are important for working with the depth data, all of which can be found in this [datasheet](https://www.intel.com/content/dam/support/us/en/documents/emerging-technologies/intel-realsense-technology/Intel-RealSense-D400-Series-Datasheet.pdf). In this section we summarize the most important things.

The D400 cameras use two imagers to detect depth. As a result, the camera can only detect depth in the overlapping field of view between the left and right imagers. This is why there is a horizontal field of view (HFOV) for the left imager _and_ a depth field of view (DFOV) which is the FOV of the overlapping area. For the D415, the HFOV is 69 degrees and the DFOV is 65 degrees. 

In addition, the depth frame is taken from the left image, which is why there is an invalid depth band on the left of the image. 

<p align='center'>
<img width="450" alt="Screen Shot 2022-07-06 at 12 02 10 PM" src="https://user-images.githubusercontent.com/64744720/177594228-a5c5e99c-cb21-4070-acd4-1aea4488b229.png">
</p>

To calculate the width of this band, you also need the baseline (B), which is the distance between the two imagers, and the distance of the scene from the camera (Z), which we arbitrarily set to 1 meter. You can see the formula in the datasheet and how we implemented it in lines 47-50 of `ReactiveAvoidance.py`. If the ratio of the widths of the invalid depth band to the total horizontal image is DBR, then

<p align='center'>
<img src="https://latex.codecogs.com/svg.image?\text{DBR} = \frac{B}{2Z\tan{(\frac{HFOV}{2}))}}" />  
</p>

## Depth Image Processing

### Reactive Avoidance
We used a simple reactive algorithm to do obstacle avoidance, under the assumption that any obstacle would take up the entire vertical length of the screen. You can see our implementation in `ReactiveAvoidance.py` In every time step we:
1. Take the middle horizontal strip of the image (twenty pixels above and below the middle)
2. Process it to reduce noise (See Noise)
3. Find the largest "gap" in the image by finding the longest sequence of pixels that have a higher depth than a given ceiling. We chose a ceiling of two meters, which can be converted to the depth frame units through the `depth_frame.get_units()` method which returns meters per depth frame units.
4. Calculate the width of the gap. 

<p align='center'>
<img src="https://latex.codecogs.com/svg.image?\text{Meters Per Pixel} = 2\frac{\text{ceiling}}{\text{image width}}\tan{\frac{DFOV}{2}}" />  
</p>

5. If the gap is less than 0.5 meters wide, then stop the drone. Otherwise fly towards the center of the gap

### Noise
Our depth image data was very noisy. This may have been fixed by following the steps to [self-calibrate](https://dev.intelrealsense.com/docs/self-calibration-for-depth-cameras) the camera in realsense-viewer, but we could not get the self-calibration to work. There is also the "shadow" phenomenon, in which all objects in the image have a "depth shadow" that is detected as being very close to the camera. This presented a challenge for us, as the camera would correctly detect the object as being far away, but would then detect the shadow as an obstacle. We eliminated noise by:
1. Taking a running average of the middle band
2. Converting the middle band to black (0) and white (1), with black being less than the ceiling and white being above
3. Using a mean filter and then rounding to eliminate "skinny" obstacles (shadows)

