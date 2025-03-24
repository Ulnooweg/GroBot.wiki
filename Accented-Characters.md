## Changing Accents
If you wish to change the supported accented characters, you must edit `lcddispfunc.py` and `config.py` accordingly. In version `1.2`, lines 60 - 132 in `lcddispfunc.py` specify the custom characters through the function `create_char()`. Two parameters are required to create a custom character: an integer from 0-7 that specifies which CGRAM slot is to be occupied, and a 5x8 array that maps the pixels using binary instructions. The following is an example of arrays mapped to look like 'é', mapped to location 5:

`# Accented é
lcd.create_char(0, [0b00010,
                   0b00100,
                   0b01110,
                   0b10001,
                   0b11111,
                   0b10000,
                   0b01110,
                   0b00000])`

After the custom character has been imported, it needs to replace any instance found in the `dictionary`. In `config.py` on line 107-132 is the function `readlocal()`. This reads the dictionary file, and replaces any instance of accented characters with the custom ones. There are 8 lines that edit csv entries using `.replace`. This command uses two parameters: the character it means to replace, and a CGRAM location integer in hexadecimal format. The following is an example of a csv entry replacing all instances of 'é' with the custom character that resembles it at location `\x00`:

`editedcsventryvalue = csventryvalue.replace('é','\x00')`

The following image shows how the current accented characters map to integers in the `create_char()` function, and the hexadecimal format found in `readlocal()`:

![Screenshot 2025-03-24 102032](https://github.com/user-attachments/assets/7e9bc2e3-7aa0-452f-9f57-c69aed63ac50)

> [!NOTE]
> In `config.py` there are 8 lines that change characters to their appropriate custom character. The first one should always reference the `editedcsventryvalue` to the `csventryvalue`. The next 7 lines recursively replace custom characters in no particular order. In other words, it does not matter which character is being replaced first.
