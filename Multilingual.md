# Multilingual Operations
The GroBot now support multilingual operations by changing the text displayed on the LCD screen. A new csv file called `dictionary` located in the `code` folder in the USB drive lists all of the statements that are displayed on the LCD screen which can be localized, including: menus, options, firmware, etc. Changing the text in this file will directly affect the text displayed.

## Translating the Dictionary
To translate the `dictionary`, go through each line and replace the statement portion with the translated text. Each line entry in `dictionary` file is associated with a unique `textid`. For example: `131,Light On Now` has a `textid` of `131` that corresponds to statement `Light On Now`.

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

## Hardware Limitations
The LCD screen currently used with v1.2 cannot display certain characters. To fix this, custom ones are imported to resemble characters in other languages. See the section on [Accented Characters](https://github.com/Ulnooweg/GroBot/wiki/Accented-Characters) for more information on supported characters, and support on changing characters to suit your needs.

Any word/statement listed in the `dictionary` cannot exceed 16 characters (including spaces) due to the size limitation of the 16x2 LCD screen. We ask that any statements imported stay within this limit.


