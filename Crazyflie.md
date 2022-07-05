# Crazyflie

We used the Crazyflie 2.0 because its open-source firmware and Python library make it easily customizable. This page details all of the software and hardware steps we took. First, you should look at Bitcraze's [tutorial](https://www.bitcraze.io/documentation/tutorials/getting-started-with-crazyflie-2-x/), which gives instructions for the Crazyflie's assembly.

## Installing Crazyflie Software

First install cflib, Bitcraze's python library for the Crazyflie:
```
git clone https://github.com/bitcraze/crazyflie-lib-python.git
cd crazyflie-lib-python
sudo pip3 install -e .
```

Then install libusb:

```
git clone https://github.com/karpierz/libusb.git libusb
python3 -m pip install --editable ./libusb
```

###### cfclient

##### Follow [these](https://github.com/bitcraze/crazyflie-lib-python/blob/master/docs/installation/usb_permissions.md) instructions to ensure the cf radio will work