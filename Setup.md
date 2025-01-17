# Setup instructions
> [!IMPORTANT]
> This instruction is for any GroBot running software 1.1 or higher. For any GroBot running version 1.0.4 or lower please refer to [Setup (V1.0.4)](https://github.com/Ulnooweg/GroBot/wiki/Setup_1.0.4). For instructions on upgrading from version 1.0.4 or lower to version 1.1 or higher please see [Updating from v1.0.4 to v1.1](https://github.com/Ulnooweg/GroBot/wiki/Setup#updating-from-v104-to-v11) in this document.

This file contains instructions for setting up/building the GroBot hardware and software.

## Hardware
Please refer to [SETTING UP YOUR GROBOT](https://github.com/Ulnooweg/GroBot/tree/main/User_Manual/SETTING%20UP%20YOUR%20GROBOT.pdf) for more details on hardware setup and building instructions.

## Software
> [!NOTE]
> This section currently only goes through the steps necessary to install or update the GroBot software, assuming that a properly configured Raspbeery Pi OS running inside a GroBot hardware already exist. The steps required to completely install GroBot software onto a fresh Raspberry Pi installation will be published at a later date. Please contact [Ulnooweg Education Centre - Engineering Department](mailto:engineering@ulnooweg.ca) for more details.

> [!CAUTION]
> There are currently 2 separate installation methods for the GroBot software. The fist one is for reinstalling/upgrading software from v1.1 onwards. The second one is for upgrading from v1.0.4 or earlier to v1.1 or later. Please choose appropriately.

### Installing/Updating GroBot software/firmware
This instruction set will install/update the GroBot software.
> [!IMPORTANT]
> These instructions only apply if you are already running GroBot software V1.1 or later. For upgrading from V1.0.4 or earlier please see [Updating from v1.0.4 to v1.1](#updating-from-v104-to-v11)

#### Downloads
1. Download the latest release of the GroBot software from [the release page](https://github.com/Ulnooweg/GroBot/releases/latest).
   - Download the file titled `Release.zip`.
2. Extract the zip file content. You should see a directory `code`.

#### Installation
1. Shutdown the GroBot.
2. Remove the USB drive from the GroBot Raspberry Pi and plug it in to the computer.
3. Navigate to the USB drive, there should be 4 folder `code`, `data`, `userdata`, and `pictures`.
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
2. Navigate to `System Info`→`System Version`. The screen should display the current software version (SW Ver) and firmware version (FW Ver). Ensure that SW Ver: displays the latest software version displayed in [the release page](https://github.com/Ulnooweg/GroBot/releases/latest).
> [!WARNING]
> Only proceed if SW Ver: is latest and FW Ver: is below the version shown in [the release page](https://github.com/Ulnooweg/GroBot/releases/latest).
3. Navigate to `System Info` and press `Update Firmware`. Wait until the process is done.
4. Once the firmware is updated. The screen should request that the SELECT button be pressed to restart the GroBot. Press SELECT and wait until it restarts.
5. Once the GroBot boots up and the LCD turns on again, navigate to `System Info`→`System Version` and checks that the System Version screen shows SW Ver: that is latest and FW Ver: that is also latest according to [the release page](https://github.com/Ulnooweg/GroBot/releases/latest). If it is the firmware is successfully updated.

### Updating from v1.0.4 to v1.1
This instruction set will update the GroBot from v1.0.4 to v1.1. Please only follow these instructions if you are running GroBot software V1.0.4 or earlier and wish to upgrade to V1.1 or later.
> [!WARNING]
> This will reset all settings to factory defaults. Please note down the settings for your enclosure before proceeding so it can be inputted later.

> [!IMPORTANT]
> These instructions only apply if you are at GroBot software V1.0.4 or earlier and wish to upgrade to V1.1 or later. For installation/upgrades of GroBot software V1.1 or later please see [Installing/Updating GroBot software/firmware](#installingupdating-grobot-softwarefirmware)

#### Downloads
1. Download the latest release of the GroBot software from [the release page](https://github.com/Ulnooweg/GroBot/releases/latest).
   - Download the file titled `Release.zip`.
2. Extract the zip file content. You should see 2 directory `code` and `userdata`.

#### Installation
1. Shutdown the GroBot.
2. Remove the USB drive from the GroBot Raspberry Pi and plug it in to the computer.
3. Navigate to the USB drive, there should be 3 folder `code`, `data`, and `pictures`.
4. Inside the `code` folder, opens the file `grobot_cfg.ini` and notes down the current settings.
5. Delete all the content of the folder `code`, `data`, and `pictures`. **DO NOT DELETE THE FOLDERS THEMSELVES**
6. Copy the content of the folder `code` extracted from `Release.zip` into the folder `code` on USB drive.
7. Copy the folder `userdata` extracted from `Release.zip` into the root level of the USB drive.
8. In the USB drive, there should now be only 4 folder: `code`, `data`, `userdata`, and `pictures` in the root level.
9. Remove the USB drive from the computer and reinsert it into the GroBot.

#### Testing
This section is for initial testing to ensure that GroBot functions properly after updating its software.
1. Turns the GroBot on. The GroBot LCD should turns on and if the current time is between the sunrise and sunset time (default is 9.30 to 18.30) the LED light should turn on.
If GroBot does not turns on. Please either attempt to reinstall the GroBot software again or consult [Troubleshooting](https://github.com/Ulnooweg/GroBot/wiki/Troubleshooting).

#### Firmware update from V1.0 to V1.1
> [!IMPORTANT]
> Firmware update is only required when instructed. Only conduct firmware update when it is mentioned in release note. Always check the current firmware version and only updates if necessary.
1. Turn the GroBot on and waits until the LCD turns on. It should be green with the current time displayed.
2. Navigate to `System Info`→`System Version`. The screen should display the current software version (SW Ver) and firmware version (FW Ver). Ensure these are 1.1 and 1.0 respectively.
> [!WARNING]
> Only proceed if SW Ver: 1.1 and FW Ver: 1.0 is shown in System Version screen.
3. Navigate to `System Info` and press `Update Firmware`. Wait until the process is done.
4. Once the firmware is updated. The screen should request that the SELECT button be pressed to restart the GroBot. Press SELECT and wait until it restarts.
5. Once the GroBot boots up and the LCD turns on again, navigate to `System Info`→`System Version` and checks that SW Ver: 1.1 and FW Ver: 1.1 is shown in System Version screen. If it is the firmware is successfully updated.