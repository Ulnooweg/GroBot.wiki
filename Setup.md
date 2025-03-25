# Setup instructions
> [!IMPORTANT]
> This instruction is for any GroBot running software version 1.1 or higher. For instructions on upgrading from version 1.0.4 or lower to version 1.1 or higher please see [Setup (Upgrades)](https://github.com/Ulnooweg/GroBot/wiki/Setup_upgrades). For any GroBot running version 1.0.4 or lower please refer to [Setup (V1.0.4)](https://github.com/Ulnooweg/GroBot/wiki/Setup_1.0.4).

This file contains instructions for setting up/building the GroBot hardware and software.

## Hardware
Please refer to [SETTING UP YOUR GROBOT](https://github.com/Ulnooweg/GroBot/tree/main/User_Manual/SETTING%20UP%20YOUR%20GROBOT.pdf) for more details on hardware setup and building instructions.

## Software
> [!NOTE]
> This section currently only goes through the steps necessary to install or update the GroBot software, assuming that a properly configured Raspbeery Pi OS running inside a GroBot hardware already exist. The steps required to completely install GroBot software onto a fresh Raspberry Pi installation will be published at a later date. Please contact [Ulnooweg Education Centre - Engineering Department](mailto:engineering@ulnooweg.ca) for more details.

### Updating GroBot software and/or firmware
This instruction set will update the GroBot software and, if necessary, update its firmware.

> [!NOTE]
> For reinstalling the GroBot software, simply follows the instructions for [Downloads](#downloads), [Installation](#installation), and [Testing](#testing) to reinstall the GroBot software.

> [!IMPORTANT]
> These instructions only apply if you are already running GroBot software V1.1 or later. For upgrading from V1.0.4 or earlier please see [Setup (Upgrades)](https://github.com/Ulnooweg/GroBot/wiki/Setup_upgrades)

#### Downloads
1. Download the latest release of the GroBot software from [the release page](https://github.com/Ulnooweg/GroBot/releases/latest).
   - Download the file titled `Release.zip`.
2. Extract the zip file content to a temporary location. You should see a directory `code`.

#### Installation
1. Shutdown the GroBot.
2. Remove the USB drive from the GroBot Raspberry Pi and plug it in to the computer.
3. Navigate to the USB drive, confirm there are 4 folder `code`, `data`, `userdata`, and `pictures`.
4. Delete all the content of the folder `code`. **DO NOT DELETE THE FOLDERS THEMSELVES**
6. Copy the content of the folder `code` extracted from `Release.zip` into the folder `code` on USB drive.
7. Remove the USB drive from the computer and reinsert it into the GroBot.

#### Testing
This section is for initial testing to ensure that GroBot functions properly after updating its software.
1. Turns the GroBot on. The GroBot LCD should turns on and if the current time is between the sunrise and sunset time (default is 9.30 to 18.30) the LED light should turn on.
If GroBot does not turns on. Please either attempt to reinstall the GroBot software again or consult [Troubleshooting](https://github.com/Ulnooweg/GroBot/wiki/Troubleshooting).

#### Firmware update
> [!IMPORTANT]
> Firmware update is only required when instructed. Only conduct firmware update when it is mentioned in release note. Always check the current firmware version and only updates if necessary.
1. Turn the GroBot on and waits until the LCD turns on. It should be green with the current time displayed.
2. Navigate to `System Info`→`System Version`. After selecting `System Version` the screen should display the current software version (SW Ver) and firmware version (FW Ver). Ensure that SW Ver: displays the latest software version displayed in [the release page](https://github.com/Ulnooweg/GroBot/releases/latest).
> [!WARNING]
> Only proceed if SW Ver: is latest and FW Ver: is below the version shown in [the release page](https://github.com/Ulnooweg/GroBot/releases/latest).
3. Navigate to `System Info` and press `Update Firmware`. Wait until the process is done.
4. Once the firmware is updated. The screen should request that the SELECT button be pressed to restart the GroBot. Press SELECT and the screen should turns red. Wait until the system reboots and the screen turns green again, displaying the "home" screen with current time displayed.
> [!NOTE]
> **For GroBot software version 1.1 only** After pressing `SELECT` button the system will reboot itself, **however the screen will not change when you press `SELECT`**. It will remain on the "press select to reboot" page until the system actually reboots, when the light will flicker once and the GroBot will go back to the main page displaying current time again. After pressing `SELECT` please be patient and wait a few minutes for this process to happen.
5. Once the GroBot boots up and the LCD turns on again, navigate to `System Info`→`System Version` and checks that the System Version screen shows SW Ver: that is latest and FW Ver: that is also latest according to [the release page](https://github.com/Ulnooweg/GroBot/releases/latest). If it is the firmware is successfully updated.