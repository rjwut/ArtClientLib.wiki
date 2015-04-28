[[Home]] > [[Artemis Packet Protocol]] > Data Types

The Artemis protocol uses the following data types:
* byte
* short (2 bytes)
* int (4 bytes)
* float (4 bytes)
* string (variable length)

## Endianness
All multi-byte data types are transmitted in [little-endian](https://en.wikipedia.org/wiki/Endianness) order (least-significant byte first). Numeric literals in this documentation, in order to follow the existing convention for many programming languages, are prefixed with `0x` and are written in big-endian order. For example, the four bytes that begin every Artemis packet are `ef be ad de`; represented as an int, this is `0xdeadbeef`.

## Numeric format
Integral types (byte, short, int) use [two's complement](https://en.wikipedia.org/wiki/Two%27s_complement) representation in binary. Floats use [IEEE 754 binary32 format](https://en.wikipedia.org/wiki/IEEE_floating_point).

## String format
Strings are represented by an int giving the length of the string in characters, followed by the string itself encoded in [UTF-16LE](https://en.wikipedia.org/wiki/UTF-16). Because UTF-16 encodes each character in two bytes, the number of bytes to read after the length value is the number of characters times two. Strings are null-terminated (`0x0000`), and the length value includes the null. Under normal circumstances, the null character would be the last two bytes read for the string; if the null character occurs earlier, the remaining bytes are meaningless and should be discarded. For brevity's sake, all values denoted as strings in this documentation are presumed to follow this format, and the string length value will not be documented separately.

### Example
To interpret the byte sequence `04 00 00 00 48 00 69 00 21 00 00 00` as a string, you would first read an int (4 bytes) to learn the string's length: `04 00 00 00`, which is four characters. In UTF-16, this is eight bytes, so you'd then read eight bytes from the stream: `48 00 69 00 21 00 00 00`. Decoded, this is `H`, `i`, `!` and `null`, which terminates the string. Thus, the byte sequence represents the string "Hi!"