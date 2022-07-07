Back to David and John SPRE 2022 [homepage](https://github.com/irom-lab/wiki/wiki/David-and-John's-SPRE-2022-Project)


We used the Crazyflie 2.0 because its open-source firmware and Python library make it easily customizable. This page details all of the software and hardware steps we took. First, you should look at Bitcraze's [tutorial](https://www.bitcraze.io/documentation/tutorials/getting-started-with-crazyflie-2-x/), which gives instructions for assembling the Crazyflie.

## Getting Started with Crazyflie Software

To use the crazyflie software, you can choose to use the [Bitcraze VM](https://github.com/bitcraze/bitcraze-vm), which comes with everything installed and preconfigured, or install the packages yourself from source. Once you have installed the VM and set it up with Virtual Box, you can start it with the command `VBoxManage startvm 'BitcrazeVM'`

### cflib

This is Bitcraze's python library for the Crazyflie.
```
git clone https://github.com/bitcraze/crazyflie-lib-python.git
cd crazyflie-lib-python
sudo pip3 install -e .
```

### Crazyradio

First install libusb:
```
git clone https://github.com/karpierz/libusb.git libusb
python3 -m pip install --editable ./libusb
```
Then follow [these](https://github.com/bitcraze/crazyflie-lib-python/blob/master/docs/installation/usb_permissions.md) instructions to set the proper usb permissions (needed for Linux)

### cfclient

This is the desktop client for the Crazyflie. Follow these installation [instructions](https://www.bitcraze.io/documentation/repository/crazyflie-clients-python/master/installation/install/). You shouldn't have to install this on the Raspberry Pi; instead install it on a laptop or PC.

### URI

The Crazyflie's Uniform Resource Identifier is the identifier for communication links with the Crazyflie. It is displayed in the client when connecting to the Crazyflie. When running scripts to control the Crazyflie, it is important to make sure the URI in the code matches the URI of the Crazyflie you wish to connect to. You can find the URI of your Crazyflie by scanning in the client. You can also change the radio URI of your Crazyflie in the client as explained in the "Firmware Configuration" section of this [guide](https://www.bitcraze.io/documentation/repository/crazyflie-clients-python/master/userguides/userguide_client/). To connect to the Crazyflie over USB, use the URI `usb://0`

### Test Crazyflie

The test/test.py script on this repo can be used to test a Crazyflie with a Flowdeck 2. It is based on course content from Professor Majumdar's MAE 345 course. The script will display all available URIs, connect to the one specified in the script, and check to see if the Flowdeck is attached. The Crazyflie will takeoff, hover for a few seconds, then drop to the ground.

## Crazyflie Firmware

Crazyflie firmware is necessary when you wish to edit the Crazyflie drivers or upload your own custom driver. These [instructions](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/building-and-flashing/build/) detail the installation steps for crazyflie-firmware. However, we ran into trouble during the installation process and ended up using the [Bitcraze VM](https://github.com/bitcraze/bitcraze-vm) for all of our flashing.

If you ever mess up the firmware, follow the steps under "Firmware Upgrade" on this [guide](https://www.bitcraze.io/documentation/repository/crazyflie-clients-python/master/userguides/userguide_client/) to re-flash the Crazyflie firmware.

## BigQuad Deck

The Big Quad Deck is an expansion deck for the Crazyflie that can be directly connected to the big drone's ESC's. Be sure to read through the "Usage" and "Development" sections of the [product page](https://www.bitcraze.io/products/bigquad-deck/). The steps in this page are mostly taken from those two sections. As the product page explains, the Flowdeck and the BigQuad interfere with each other on a certain pin. That is what most of the following patches address.

### Hardware Patch
First, solder a patch on the Flowdeck from the IO3 pin to the IO1 pin. For reference, here is the Flowdeck [schematic](https://www.bitcraze.io/documentation/hardware/flow_deck_2/flow-deck-v2-reva.pdf). The product page says to cut the trace of the IO3 pin on the Flowdeck, but we cut the pin on the headers and this also worked.

### Software Patch
The necessary software patches are implemented in the firmware folder of this repo. You can make and flash from there.

To do the patches yourself: Go to the cloned crazyflie-firmware repo (in our case it was already cloned on the Bitcraze VM). Open the flowdeck driver (`crazyflie-firmware/src/deck/drivers/src/flowdeck_v1v2.c`) and change all references to the IO3 pin to IO1.

Line 81: Change `#define NCS_PIN DECK_GPIO_IO3` to `#define NCS_PIN DECK_GPIO_IO1`.

Line 200: Change `.usedGpio = DECK_USING_IO_3,` to `.usedGpio = DECK_USING_IO_1,`.

Line 247: Change `.usedGpio = DECK_USING_IO_3,` to `.usedGpio = DECK_USING_IO_1,`.

### Flashing the Updated Drivers
Inside of the crazyflie-firmware directory, run `make clean`. 

Then set the necessary parameters (detailed on the product page) using `make menuconfig`. A GUI will show up. Navigate to "Expansion Deck Configuration".
<p align='center'>
<img width="450" alt="Screen Shot 2022-07-07 at 11 18 28 AM" src="https://user-images.githubusercontent.com/64744720/177810111-b35488ce-57cb-435f-93f3-3e0f196b04dc.png">
</p>

Make sure "Support the BigQuad deck" and "Enable Bigquad deck capabilities" are activated, but "Enable Bigquad deck PM" is not.
<p align='center'>
<img width="450" alt="Screen Shot 2022-07-07 at 11 18 44 AM" src="https://user-images.githubusercontent.com/64744720/177810199-f4f43f51-0dd4-4fbc-94e0-61e87e869318.png">
</p>

Save the configuration.
<p align='center'>
<img width="450" alt="Screen Shot 2022-07-07 at 11 18 53 AM" src="https://user-images.githubusercontent.com/64744720/177810251-5fef2e63-4ed3-428d-ae4c-d03e92a52993.png">
</p>

These steps may also be substituted with editing the config files and setting the appropriate flags, but we were not able to get this to work.

Now run `make` and then `make cload`. There will be a prompt to restart the Crazyflie in bootloader mode. To do this, make sure the Crazyflie is off, then hold the power button and release when the blue light blinks. You should see both blue lights on. The updated firmware will then be flashed to the Crazyflie. Note that, if the patches worked, then the motors will not spin on startup.

### Test BigQuad Deck
To see if your patches worked, use cfclient to connect to the Crazyflie with the BigQuad and Flowdeck attached. Open the parameters tab by going to View -> Tabs and checking the "Parameters" box. There should now be a Parameters tab next to the main "Flight Control" tab. If the patches worked, under "deck" you should see a 1 next to the "bcBigQuad" and "bcFlow2" parameters.
<p align='center'>
<img width="500" alt="Screen Shot 2022-07-07 at 11 24 12 AM" src="https://user-images.githubusercontent.com/64744720/177811269-4da9281b-d31b-4890-b8ad-0ddafddd0cf8.png">
</p>

