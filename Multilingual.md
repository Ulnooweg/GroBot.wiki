# Multilingual Operations
The GroBot now support multilingual operations by changing the text displayed on the LCD screen. A new csv file called `dictionary` lists all of the localized statements that are displayed which include: menus, options, firmware, etc. Changing the lines in this file will directly affect the text displayed.


## Translating the Dictionary
To translate the `dictionary`, go through each listed statement and replace them. Each `dictionary` entry is associated with a unique `textid`. For example: `131,Light On Now` has a text id of 131 . This ensures the location of the text within the code doesn't change. Write and replace each statement with the translated word. The main drawback from translating the text is it may contain characters that are not supported. See the section on accented characters for more information.


## Hardware Limitations
> [!WARNING]
> The LCD screen currently used with v1.2 cannot display certain characters. To fix this, custom ones are imported to resemble characters in other languages. See the section on Accented characters for the list of supported characters.
Any word/statement listed in the `dictionary` cannot exceed 16 characters (including spaces) due to the size limitation of the 16x2 LCD screen. We ask that any statements imported stay within this limit.


