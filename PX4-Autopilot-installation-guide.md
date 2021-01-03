## Prerequisites
Check out [PX4 documentation](https://docs.px4.io/master/en/dev_setup/dev_env_linux_ubuntu.html)

## Compiling
### Dev Board C
Steps:
1. run `git clone git@github.com:nusrobomaster/PX4-Autopilot.git --recursive`
1. `cd PX4-Autopilot` to enter the directory
1. run `make robomaster_dev-c_default -j4` to compile
1. Ensure `robomaster_dev-c_default.px4` is inside the ./build/robomaster_dev-c_default/ directory

## Flashing (no jumper wires required)
### QGroundControl
TODO
### Command line
Steps:
1. in the PX4 directory, run `make robomaster_dev-c_default upload`
1. the command line will prompt for usb device, plug in the dev board or reset the dev board

## After flashing the dev board will reboot and is accessible via QGroundControl