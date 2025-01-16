# Troubleshooting (V1.0.4)
> [!IMPORTANT]
> This instruction is for any GroBot running software version 1.0.4 or lower. For any GroBot running version 1.1 or higher please refer to [Troubleshooting](https://github.com/Ulnooweg/GroBot/wiki/Troubleshooting.md)

## Table of Contents
[Accessing the system log](#accessing-the-system-log)

[USB Drive corruption](#usb-drive-corruption)

[Growth Enclosure Not Working](#growth-enclosure-not-working)

[Bug report](#bug-report-support)

## Accessing the system log
> [!IMPORTANT]
> Previously it is possible to access GroBot underlying OS terminal interface via wifi using SSH. As of V1.1, this is no longer possible and instructions has been deprecated.

To access the system logs for the GroBot, please first access the terminal either via SSH or otherwise (see [Accessing Terminal](https://github.com/Ulnooweg/GroBot/wiki/FAQ#accessing-terminal) and [Terminal Login Password](https://github.com/Ulnooweg/GroBot/wiki/FAQ#terminal-login-password)). Then enter the command:
> journalctl -u grobot.service -n 1000 --no-pager
* Scroll using the scroll wheel.
* Press Ctrl+C to exit the log.

## USB Drive corruption
If the USB drive is become corrupted, please:
1. Reformat it into FAT32. On Windows, this can be done via the Raspberry Pi imager then choosing `ERASE` under Operating Systems option.
2. Afterwards, create 3 folders in the FAT32 USB drive. Ensure it is spelled properly in all lower case:
   * pictures
   * data
   * code
3. Follow the steps to reinstall the GroBot software with factory settings in [setup](https://github.com/Ulnooweg/GroBot/wiki/Setup_1.0.4#installingupdating---reset-grobot-to-factory-settings)

## Growth Enclosure Not Working
For specific troubleshooting steps, refer to [USING YOUR GROBOT](https://github.com/Ulnooweg/GroBot/blob/main/User_Manual/USING%20YOUR%20GROBOT.pdf) section 4.0, troubleshooting.

## Bug Report-Support
If you still encountered an unresolved problem after following the troubleshooting instructions for the GroBot, please either:

1. Submit a bug report in this GitHub repository [issues tab](https://github.com/Ulnooweg/GroBot/issues). Including all relevant information as asked by the bug report template, especially the logs. Please do not modify the labels, assignees, milestones, or any other information except title and description.

2. Contact the development team at [Ulnooweg Education Centre - Engineering Department](mailto:engineering@ulnooweg.ca).