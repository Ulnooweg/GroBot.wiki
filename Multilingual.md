# Multilingual Operations
The GroBot now support multilingual operations by changing the text displayed on the LCD screen. A new csv file called `dictionary` located in the `code` folder in the USB drive lists all of the statements that are displayed on the LCD screen which can be localized, including: menus, options, firmware, etc. Changing the text in this file will directly affect the text displayed.

## Translating the Dictionary
### Using premade dictionary files
A number of premade dictionary files are made available under `Software`→`translations` folder, it is linked [here](https://github.com/Ulnooweg/GroBot/tree/main/Software/translations). The folder will contain dictionary file with the name structure `dictionary_xx_Para_vN.n` where:
- `xx` = language code of the translation using ISO 639, with exception to Mi'kmaq which uses mq
- `Para` = additional notes such as machine denoting that it has been machine translated
- `vN.n` denoting the GroBot software version it is made for where N.n = version number (1.1, 1.2 etc,)

> [!WARNING]
> When downloading a premade dictionary file, please ensure that you are downloading the correct version for your current GroBot software or the LCD screen may not display correctly.

To use the premade file, simply:
1. Download the files you wish to use from the `translations` folder and rename it `dictionary` with no file extension.
2. Power down, remove the USB from the GroBot, and insert it into a computer.
3. In the `code` directory in the GroBot, delete the existing `dictionary` file.
4. Copy the downloaded `dictionary` file into the `code` folder on the USB.
5. Plug the USB into the GroBot and turns it on. It is now translated.

### Manual Translations
To translate the `dictionary` file manually, go through each line and replace the statement portion with the translated text. Each line entry in `dictionary` file is associated with a unique `textid`. For example: `131,Light On Now` has a `textid` of `131` that corresponds to statement `Light On Now`.

To translate the display text:
1. Power off the GroBot, remove the USB drive, and plugs it in to a computer.
2. Navigate to `dictionary` file in the `code` folder located in the root of the USB drive.
3. Open the `dictionary` file in a text editor.
4. Find the line containing the text you want to translate, it should be in the format `textid,statement`.
> [!WARNING]
> Ensure that the translation only contains special lower-case accented characters `é,à,è,ê,ô,û,â` for French and `ɨ` for Mi'kmaq.

> [!WARNING]
> The screen can only display 16 character (space included) per line, ensure that the translated text is only 16 characters long when spaces are included or the text may not be displayed properly.

> [!CAUTION]
> Do not change the `textid` portion in each line, only change the `statement` portion after the comma or the GroBot may not work properly.
5. Change the statement portion to the desired translation and save the file.
6. Plugs the USB back into the GroBot and boot the machine up. The text should now be fully translated.

## Further information
As of GroBot software v1.2, the  LCD screen are pre-programmed with 8 special characters `é,à,è,ê,ô,û,â` for French and `ɨ` for Mi'kmaq. More detailed information, including changing the pre-programmed characters to others as required, are located in [Accented Characters](https://github.com/Ulnooweg/GroBot/wiki/Accented-Characters).