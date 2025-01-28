# Changelog
This file lists all the historical changelogs of the project as published publicly on this Github repository.

Note: The (#XX) represent github issues related to the problem. For example (#13) represent issues number 13 in the [GroBot issues tracker](https://github.com/Ulnooweg/GroBot/issues) which is accessible by appending the number after issues like `https://github.com/Ulnooweg/GroBot/issues/13` for issues (#13).

## Table of Contents
### Programs Changelogs
[V1.2](#v12)

[V1.1](#v11)

[V1.0.4](#v104)

[V1.0.3](#v103)

### Firmware Updates
[V1.1](#v11-fw)


## Programs Changelogs
### V1.2
General GroBot stability improvements to enhance the user's experience.


### V1.1
General GroBot stability improvements to enhance the user's experience.

Additional features including:
- LCD button press action has been unified to be more consistent.
- Added button to immediately record current readings to excel output file (this operation is usually done at XX:25)
- Added button to immediately write the current GroBot system log to output logfile, alongside standardizing key indicators and output for errors.
- Added button to update GroBot firmware.
- Added LCD functionality to display live reading of the current soil moisture level.
- Added LCD functionality to display current GroBot software and firmware version.
- Moved "take picture now" to the bottom of the manual controls menu.
- Rework "edit time" options to include changing the GroBot system date.
- Split the option to turn the camera on/off into 2 options: "Camera On" and "Camera Off"
- Separated user configuration data store into a separate "userdata" folder so it is not wiped on software updates to "code" folder.
- Added functions and features to allow exports of GroBot system logs to USB drive.

Bugfixes including:
* Fix "stop watering now" sometimes resulting in the LCD being stuck on water transition screen. (#2)
* Fix sometimes that after an action has ended the screen is still stuck on the colour blue. (#3)
* Fix text in "Stop Watering Now" being cut off. (#1)
* Fix sometimes pressing "stop watering now" turns text weird into alien letters. (#4)
* Fix improper return such that after finishing settings input it did not properly return to previous screen. (#30)
* Fix display error in which the soil moisture thresthold menu adds extra percentage sign when scrolling from 2 to 1 digits. (#23)
* Fix possible name conflict between picamera Python module and custom picture taking script picamera.py. (#9)

### V1.0.4
Updated header notes and specifications in some code.<br/>
Documentation update.

### V1.0.3
First release version

## Firmware Update
### V1.1-FW
The following changes are made to the underlying linux systems:
- Comment out `SystemMaxUse` so it is back to default of 4GB log to increasing logging limit and ensure smoother troubleshooting.<br/>
- Turn off wifi using rfkill.<br/>
- Turn off Bluetooth using rfkill.<br/>
- Update grobot systemd unit file to implement restart rate limit.<br/>
- Removed unused grobotboot systemd process and associated unit file and symbolic link.<br/>