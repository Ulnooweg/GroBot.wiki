# Known Issues
This page list currently known issues by the updates they are expected to be mitigated. It is based on the GroBot github bug tracker. For more complete and detailed information please visit [GroBot issues tracker](https://github.com/Ulnooweg/GroBot/issues)

Note: The (#XX) represent github issues related to the problem. For example (#13) represent issues number 13 in the [GroBot issues tracker](https://github.com/Ulnooweg/GroBot/issues) which is accessible by appending the number after issues like `https://github.com/Ulnooweg/GroBot/issues/13` for issues (#13).

> [!NOTE]
> This is a non-exhaustive list. For more information please refer to [GroBot issues tracker](https://github.com/Ulnooweg/GroBot/issues) or contact [Ulnooweg Education Centre - Engineering Department](mailto:engineering@ulnooweg.ca).

## Expected to be mitigated in V1.1.1
Some known issues expected to be mitigated in V1.1.1 includes:
- The LCD screen momentary changed to red before switching back to green upon confirming a settings change in `EDIT SETTINGS`. (#41)
- Pressing `FAN ON` in `MANUAL CONTROLS` using the LCD caused the screen to be stuck blue and do not return properly to previous screen. (#42)
- Internal logs log intermittent read error in the soil humidity module and systemd configuration options. (#46) (#47)

## Expected to be mitigated in V1.2
Some known issues expected to be mitigated in V1.2 includes:
- Camera is not working if installed. (#45)
- In some instance, GroBot code do not restart as expected and requires a hard system reset. (#37)
- Water level sensor is not working as expected. (#16)

## Not expected to be mitigated
Some known issues not expected to be mitigated includes:
- Screen turns into alien character (a%$@#du) in some rare instances upon coming into contact with the user's finger:
  * This may possibly be due to static electricity between the user and the screen.
  * The plastic shielding around the screen and buttons should provide some protection against static electricity from direct contact but in some rare occurrences the problem may persist.
  * Recommended to avoid placing GroBot in carpeted or high static environment and to ground yourself before using the GroBot.
  * If this issue pops up, please turn the GroBot off and on again using the power switch to cold-reboot the system.