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