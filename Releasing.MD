# Releasing instructions
This file list steps to make a proper release specific to this project.

1. Make sure the [changelog file](/Docs/CHANGELOG.MD) is updated with the version about to be released and thet the [setup file](/Docs/Setup.md) is updated with appropriate instructions for release version.
2. Make sure all the versions in the code has been properly updated:
   - All `#Version: x.y` in code
   - All `#Version: x.y` in ulnoowegdat database csv file, including associated `version,1.1`
   - All `#Firmware Version: x.y` and associated `fw_version,1.0` in ulnoowegdat database csv file
   - If needed, ensure proper fw update script if it is being included. The script should:
     * The script should be named `updatefwvx.y.py`
     * The script `fw_update_version = x.y` in the code should be the proper version the script is updating to
     * The script code: and description: header should be updated
3. Following proper procedures as outlined in the [contributing document](/Docs/CONTRIBUTING.md), merge all code for that release into main.
4. Copy the folder `code` and `systemd_bootfile` under the `Software` folder into another folder called `Release`. Zip the folder `Release` into a zip file called `Release.zip`.
5. Delete the file `grobot_cfg.ini` from the `code` folder and rename the folder `Release` to `Release-keepsettings`. Zip the folder `Release-keepsettings` into a zip file called `Release-keepsettings.zip`.
6. Using the appropriate tool, get the file hash in SHA-512 format for both `Release-keepsettings.zip` and `Release.zip` file.
   - For Windows, use powershell with the command:
     > Get-FileHash "\<PATH\>" -Algorithm SHA512 | Format-List
7. Create a release:
   * Titled `Release vx.y.z` as appropriate
   * Body contains `GroBot software update version x.y.z` as first line in the body.
   * List all changes under `Changes:` using information from the [changelog file](/Docs/CHANGELOG.MD).
   * In the `Note:` section, it should contain:
     - `Please consult [setup file](https://github.com/TNarakol-UEC/GroBot/blob/vx.y.z/Docs/Setup.md) for instructions on software installations.` where vx.y.z is the release version.
     - `The software file "Release.zip" can be verified by the SHA-512 checksum: ...CHECKSUM...`
     - `The software file "Release-keepsettings.zip" can be verified by the SHA-512 checksum: ...CHECKSUM...`
8. Add the 2 zip files `Release.zip` and `Release-keepsettings.zip` as a binary to the release.
9. Set target to main and the tag to be `vx.y.z` where vx.y.z represent the release version.
10. Now release.