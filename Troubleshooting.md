# Troubleshooting
> [!IMPORTANT]
> This instruction is for any GroBot running software 1.1 or higher. For any GroBot running version 1.0.4 or lower please refer to [Troubleshooting (V1.0.4)](https://github.com/Ulnooweg/GroBot/wiki/Troubleshooting_1.0.4)

## Table of Contents
[Accessing the system log](#accessing-the-system-log)

[USB Drive corruption](#usb-drive-corruption)

[Growth Enclosure Not Working](#growth-enclosure-not-working)

[Verbose Logging](#verbose-logging)

[Bug report](#bug-report-support)

## Accessing the system log
To access the system logs for the GroBot, please:
1. Export the log file either by:
   - Using the LCD screen, navigate to `System Info` → `Log Export`. Upon pressing `Log Export`, the system should display `Log exported successfully!!`.
   - If the LCD screen is inaccessible, restart the GroBot by turning it off and on again using the primary power switch. Wait until the LCD screen turns on again. Upon booting, the logfile should be automatically exported.
2. Shut the GroBot down.
3. Unplug the USB drive from the GroBot Raspberry Pi.
4. Plug the USB drive into a computer. The logfile is located in the folder `userdata` as `logfile.log` with the newest entry being on top.

## USB Drive corruption
If the USB drive is become corrupted, please:
1. Reformat it into FAT32. On Windows, this can be done via the Raspberry Pi imager then choosing `ERASE` under Operating Systems option.
2. Afterwards, create 3 folders in the FAT32 USB drive. Ensure it is spelled properly in all lower case:
   * `pictures`
   * `data`
   * `code`
   * `userdata`
     - (note that the data in this folder must be recreated separately than installation steps from step 3, see step 4)
3. Follow the steps to reinstall the GroBot software in [setup](https://github.com/Ulnooweg/GroBot/wiki/Setup#updating-grobot-software-andor-firmware). Note that after completion of step `5. Copy the content of the folder code extracted from Release.zip into the folder code on USB drive.`, please complete step 4 below before proceeding with step 6 as normal.
4. As the `userdata` folder has been destroyed, it must be restored by:
   1. Download userdata folder from [v1.1 release](https://github.com/Ulnooweg/GroBot/releases/download/v1.1/userdata.V1.1.zip) as  `userdata.V1.1.zip`
   2. Extract the ZIP file, you should see a `userdata` folder.
   3. Copy all the content of the extracted `userdata` folder onto the `userdata` folder on the USB drive.
   4. Remove the USB drive from the computer and insert into GroBot. It should functions normally albeit with default settings.

## Growth Enclosure Not Working
For specific troubleshooting steps, refer to [USING YOUR GROBOT](https://github.com/Ulnooweg/GroBot/blob/main/User_Manual/USING%20YOUR%20GROBOT.pdf) section 4.0, troubleshooting.

## Verbose logging
In some case, it is desirable that the details of events logged into the logfile are increased to aid in troubleshooting. There are 3 levels of verbosity available:
1. Verbosity 0 - This is the default verbosity and will only produce standardized error message in the log file.
2. Verbosity 1 - This represents increased verbosity and will log both the GroBot error and all its actions and decisions in the logfile as standard message.
3. Verbosity 2 - This represents maximum verbosity and will allow Python traceback, alongside the standard message, to also be recorded in the logfile.

To change verbosity:
1. Poweroff the GroBot and unplug the USB drive. Plug the USB drive into a computer.
2. In the USB drive, navigates to the file `mainflags` in the folder `code`.
3. Under the text `DebugState,0` change the number `0` to either `1` or `2` as desired, corresponding to the desired verbosity level.
4. Save the file, unplug the USB drive, plugs it back into the GroBot, and start the GroBot. Logging should now be verbose to the level specified.

## Bug Report-Support
If you still encountered an unresolved problem after following the troubleshooting instructions for the GroBot, please either:

1. Submit a bug report in this GitHub repository [issues tab](https://github.com/Ulnooweg/GroBot/issues). Including all relevant information as asked by the bug report template, especially the logs. Please do not modify the labels, assignees, milestones, or any other information except title and description.

2. Contact the development team at [Ulnooweg Education Centre - Engineering Department](mailto:engineering@ulnooweg.ca).