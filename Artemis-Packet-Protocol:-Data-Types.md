[[Home]] > [[Artemis Packet Protocol]] > Data Types

The following is a complete list of the data types currently believed to exist:
* byte
* short (2 bytes)
* char (2 bytes, UTF-16)
* int (4 bytes)
* float (4 bytes)
* long (8 bytes)
* string (variable)

All multi-byte data types are transmitted in little-endian order (least-significant byte first). (Note: Java numeric literals are big-endian.)

Strings are transmitted by first sending an int giving the length of the string in characters, then the characters themselves, then a null character (``0x0000``). The value transmitted for the string length includes the null. Since characters are two bytes each (unicode), the number of bytes to read after the string length is the number of characters times two. Note that it may be possible for the length value to include bytes after the null character; any such bytes should be discarded. For brevity's sake, anywhere a string value is documented in a packet, it is presumed to include the length value; it is not documented as being separate from the string.