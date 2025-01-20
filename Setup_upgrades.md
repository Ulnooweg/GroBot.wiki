# Upgrades instructions
> [!IMPORTANT]
> This instruction is for upgrading the GroBot software from version 1.0.4 or lower to version 1.1 or higher. For any GroBot running version 1.1 or higher please refer to [Setup](https://github.com/Ulnooweg/GroBot/wiki/Setup). For any GroBot running version 1.0.4 or lower please refer to [Setup (V1.0.4)](https://github.com/Ulnooweg/GroBot/wiki/Setup_1.0.4).

This file contains instructions for upgrading the GroBot from V1.0.4 or lower to V1.1 or higher. There are 2 separate steps, upgrading from V1.0.4 to V1.1 including firmware updates. Then further upgrades into more recent version after 1.1 if any exists.

## STEP 1: Updating from v1.0.4 to v1.1
This instruction set will update the GroBot from v1.0.4 to v1.1.

> [!WARNING]
> This will reset all settings to factory defaults. Please note down the settings for your enclosure before proceeding so it can be inputted later.

> [!IMPORTANT]
> These instructions only apply if you are at GroBot software V1.0.4 or earlier and wish to upgrade to V1.1. For upgrades of GroBot software V1.1 or later please see [Setup](https://github.com/Ulnooweg/GroBot/wiki/Setup).

### Downloads
1. Download the V1.1-upgrades release of the GroBot software from [the release page](https://github.com/Ulnooweg/GroBot/releases/tag/v1.1).
   - Download the file titled `Release.V1.1-upgrades.zip`.
2. Extract the zip file content to a temporary location. You should see 2 directory `code` and `userdata`.

### Installation
1. Shutdown the GroBot.
2. Remove the USB drive from the GroBot Raspberry Pi and plug it in to the computer.
3. Navigate to the USB drive, confirm there are 3 folder `code`, `data`, and `pictures`.
4. Create a new folder called `userdata`, there should now be 4 folder: `code`, `data`, `userdata`, and `pictures` in the root level.
5. Inside the `code` folder, open the file `grobot_cfg.ini` and note down the current settings. **The reset will remove all user settings.**
6. Delete all the content of the folder `code`, `data`, and `pictures`. **DO NOT DELETE THE FOLDERS THEMSELVES**
7. Copy the content of the folder `code` extracted from `Release.V1.1-upgrades.zip` into the folder `code` on USB drive.
8. Copy the content of the folder `userdata` extracted from `Release.V1.1-upgrades.zip` into the folder `userdata` on USB drive.
9. In the USB drive, confirm there are now 4 folder: `code`, `data`, `userdata`, and `pictures` in the root level.
10. Remove the USB drive from the computer and reinsert it into the GroBot.

### Testing
This section is for initial testing to ensure that GroBot functions properly after updating its software.
1. Turns the GroBot on. The GroBot LCD should turns on and if the current time is between the sunrise and sunset time (default is 9.30 to 18.30) the LED light should turn on.
If GroBot does not turns on. Please either attempt to reinstall the GroBot software again or consult [Troubleshooting](https://github.com/Ulnooweg/GroBot/wiki/Troubleshooting).

### Firmware update from V1.0 to V1.1
> [!IMPORTANT]
> Firmware update is only required when instructed. Only conduct firmware update when it is mentioned in release note. Always check the current firmware version and only updates if necessary. **In this instance, upgrades of GroBot software from V1.0.4 to V1.1 also necessitates firmware upgrades from V1.0 to V1.1 as well.**
1. Turn the GroBot on and waits until the LCD turns on. It should be green with the current time displayed.
2. Navigate to `System Info`→`System Version`. After selecting `System Version` the screen should display the current software version (SW Ver) and firmware version (FW Ver). Ensure these are 1.1 and 1.0 respectively.
> [!WARNING]
> Only proceed if SW Ver: 1.1 and FW Ver: 1.0 is shown in System Version screen.
3. Navigate to `System Info` and press `Update Firmware`. Wait until the process is done.
4. Once the firmware is updated. The screen should request that the SELECT button be pressed to restart the GroBot. Press SELECT and wait until it restarts.
> [!NOTE]
> After pressing `SELECT` button the system will reboot itself, **however the screen will not change when you press `SELECT`**. It will remain on the "press select to reboot" page until the system actually reboots, when the light will flicker once and the GroBot will go back to the main page displaying current time again. After pressing `SELECT` please be patient and wait a few minutes for this process to happen.
5. Once the GroBot boots up and the LCD turns on again, navigate to `System Info`→`System Version` and checks that SW Ver: 1.1 and FW Ver: 1.1 is shown in System Version screen. If it is the firmware is successfully updated.

## STEP 2: Updating from v1.1 to latest
This step is only required if there are further GroBot software version beyond 1.1 that has been released. To upgrade from GroBot software version 1.1 onwards, simply follow the instructions in [Setup](https://github.com/Ulnooweg/GroBot/wiki/Setup#updating-grobot-software-andor-firmware).