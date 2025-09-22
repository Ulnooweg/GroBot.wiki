# Changelog
This file lists all the historical changelogs of the project as published publicly on this Github repository.

Note: The (#XX) represent github issues related to the problem. For example (#13) represent issues number 13 in the [GroBot issues tracker](https://github.com/Ulnooweg/GroBot/issues) which is accessible by appending the number after issues like `https://github.com/Ulnooweg/GroBot/issues/13` for issues (#13).

## Table of Contents
### Programs Changelogs
[V2.0](#v20)

[V1.2](#v12)

[V1.1](#v11)

[V1.0.4](#v104)

[V1.0.3](#v103)

### Firmware Updates
[V1.2](#v12-fw)

[V1.1](#v11-fw)


## Programs Changelogs
### V2.0
> [!IMPORTANT]
> Version 2.0 update is a major change and is incompatible with prior hardware as it requires new hardware not included in prior version all the way until V1.2.

Major change from physical keyed LCD to touchscreen, including hardware changes:
- Implementation of LCD screen and associated feature using Qt for Python.
- Implementation of translation using manual replacement method.
- General bugfixes and code cleanup.
- Implement water level sensing using current measurement.
- Implement live data charting.
- Other general bug fixes and improvements.

### V1.2
General GroBot stability improvements to enhance the user's experience.

Additional features including:
- Manual fan control now turns it on for fixed 10s instead of default 30s.
- Reduce log clutter by suppressing GroBot camera output to command line.
- GroBot camera timestamp now uses ISO 8601 format as defined by the Government of Canada.
- Implemented thread locking for file access to prevent race condition potential causing failure.
- Implemented automatic restarts after errors occured.
- Implemented LCD display error handling. The display will now change to read upon encountering and error which may requires a system reboot. This also implemented additional lcd function code in a separate file to prevent import loops.
- Code cleanup.
- Multiligual translation. The GroBot now support changing the display text using a dictionary file. For more information please see [Multilingual](https://github.com/Ulnooweg/GroBot/wiki/Multilingual).
- Flag-based execution. This ensures the GroBot will attempt to retry its last unfinished action again even after a reboot or power loss.
- Improved paraellism. Implement proper thread naming and checking so that a thread is not spawned if a thread of the same name exists, preventing concurrent action on the same actuator.
- Limited picture size from GroBot to 512kb to save space.

Bugfixes including:
* Properly implement sudo call in lcddispfunc to fix errors in some edge cases.
* Fix unintended colour change when using the LCD display by removing unneeded multi-threading.
* Fix a bug which may occur during data export operation to datalog excel xlsx file. The Excel file has been deprecated and datalogging now output to a standard, comma-delimited, csv file instead.
* Changed timezone to UTC from AST/ADT to avoid unintended automatic daylight switching that is only based on Atlantic region.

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
### V1.2-FW
The following changes are made to the underlying linux systems:
- Update grobot systemd unit file to properly implement rate limit.<br/>
- Remove unattended upgrades and related packages to improve system stability.<br/>
- Remove old datalog.xlsx file.<br/>

### V1.1-FW
The following changes are made to the underlying linux systems:
- Comment out `SystemMaxUse` so it is back to default of 4GB log to increasing logging limit and ensure smoother troubleshooting.<br>
- Turn off wifi using rfkill.<br/>
- Turn off Bluetooth using rfkill.<br/>
- Update grobot systemd unit file to implement restart rate limit.<br/>
- Removed unused grobotboot systemd process and associated unit file and symbolic link.<br/>