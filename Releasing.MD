# Releasing instructions
This file list steps to make a proper release specific to this project.

1. Make sure the [changelog](https://github.com/Ulnooweg/GroBot/wiki/CHANGELOG) is updated with the version about to be released and that the [setup file](https://github.com/Ulnooweg/GroBot/wiki/Setup) is updated with appropriate instructions for release version. This include any firmware updates made.
2. Make sure all the versions in the code has been properly updated:
   - Make sure any files in userdata are not touched or pushed to update, including fw_version in ulnoowegdat.
   - All `#Version: x.y` in codefiles
   - All `#Version: x.y` in software version csv file (softver in code folder) , including associated `version,x.y`
3. Following proper procedures as outlined in the [contributing document](https://github.com/Ulnooweg/GroBot/blob/main/Docs/CONTRIBUTING.md), merge all code for that release into main.
4. Zip the folder `code` under the `Software` folder into a zip file called `Release.zip`.
   - Also zip up both the folder `code` and `userdata` into a zip file called `Ulnooweg-Autoinstall.usz`.
5. Using the appropriate tool, get the file hash in SHA-512 format for `Release.zip` file.
   - For Windows, use powershell with the command:
     > Get-FileHash "\<PATH\>" -Algorithm SHA512 | Format-List
   - If the hashes cut off, expand the terminal to full screen.
6. Create a release:
   * Titled `Release (Software vx.y, Firmware vm.n)` as appropriate.
     - Note that software and firmware version may differ.
     - Firmware version is the latest that is updated to by the file updatefw.py
   * Body contains `GroBot software update version x.y, Firmware version m.n` as first line in the body.
   * Use \[!Important\] tag as appropriate. If used it should be followed by a **Bolded** header and content in separate line. For example for firmware update containing releases use:
   ```
   > [!IMPORTANT]
   > **Firmware Update**
   > This update includes firmware update to Vm.n. Please follow the appropriate instructions in the [wiki page for Setup - Firmware update](https://github.com/Ulnooweg/GroBot/wiki/Setup#firmware-update) after the software update has been installed.
   ```
   * List all changes under `Changes:` using information from the [changelog](https://github.com/Ulnooweg/GroBot/wiki/CHANGELOG).
     - It should be in a collapsible header using the format:
     ```
     <details>
       <summary>Changes:</summary>
     CONTENT
     </details>
     ```
   * List all firmware changes under `Firmware Changes:` using information from the [changelog](https://github.com/Ulnooweg/GroBot/wiki/CHANGELOG) if needed.
     - It should be in a collapsible header using the format:
     ```     
     <details>
       <summary>Firmware Changes:</summary>
     CONTENT
     </details>
     ```
   * In the `Note:` section, it should be written with the guidance information, and any other notes as appropriate:
     ```
     Note:
     - Please consult [setup file section on software updates](https://github.com/Ulnooweg/GroBot/wiki/Setup#updating-grobot-software-andor-firmware) for instructions on software updates.
     - The software file "Release.zip" can be verified by the SHA-512 checksum: ~checksum~
     - The software file "Ulnooweg-Autoinstall.usz" can be verified by the SHA-512 checksum: ~checksum~
     ```
8. Add the zip file `Release.zip` and `Ulnooweg-Autoinstall.usz` as a binary to the release.
9. Set target to main and the tag to be `vx.y.z` where vx.y.z represent the release version.
10. Now release.