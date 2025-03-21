# Multilingual Operations
The GroBot now support multilingual operations by changing the text displayed on the LCD screen. This is done via change the text in the `dictionary`. In this file is a list of all the localized statements that are displayed which include: menus, firmware, sensor readouts, etc. Changing the lines in this file will directly affect the text displayed. 

## Accented Characters
> [!IMPORTANT]
> Due to the hardware limitations of the LCD screen only 8 accented characters are supported at a given time. This means if you wish to add translated text, you must check for any unsupported characters.

There are currently 8 supported characters that come with v1.2: `é,à,è,ê,ô,û,â` and `ɨ`. These were selected due to their frequency in the French language. However, not all words in French may be supported. Each one of these characters are created using the `create_char()` function, which requires an address to write to and an array of binary instructions indicating which pixels to turn on.

> [!WARNING]
> Using words or statements with unsupported characters may result in unexpected displayed text. Be sure to change the custom characters in `lcddsipfunc.py`.

## Translating the Dictionary
To translate the `dictionary`, go through each listed statement and replace them. Each `dictionary` entry is associated with a unique `textid`. For example: `131,Light On Now` has a text id of 131 . This ensures the location of the text within the code doesn't change. 


