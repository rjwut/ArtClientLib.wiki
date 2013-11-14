[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > OtherShipUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x06``?, _direction:_ in

Provides an update on the status of civilian ships. Note: Currently, the Artemis 1.7 API code indicates that this packet can contain updates for multiple civilian ships, yet provides only one object ID. This cannot be right; either the object ID is actually encoded in one of the unknown fields for each ship, or this packet can only contain data for one ship.

# Payload

## Object type (byte)
Always ``0x06`` (civilian ship).

## Object ID (int)
A unique identifier assigned to the object.

## Bit field (5 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. X position
2. Hull ID
3. Fleet?
4. unknown
5. unknown
6. unknown
7. unknown
8. Name

Byte 2:

1. unknown
2. unknown
3. Velocity
4. Heading
5. Steering?
6. unknown
7. Z position
8. Y position

Byte 3:

1. System damage?
2. System damage?
3. unknown
4. unknown
5. Aft shield
6. Aft shield max
7. Fore shield
8. Fore shield max

Byte 4:

1. Shield frequency B
2. Shield frequency A
3. unused?
4. unused?
5. unused?
6. unused?
7. System damage?
8. System damage?

Byte 5:

1. unused
2. unused
3. unused
4. unused
5. unused
6. Shield frequency E
7. Shield frequency D
8. Shield frequency C

## Ship data (array)
Vessel data is read until a null is encountered when reading in a new ship or the end of the packet is reached. For each ship, data is read in the following order, including only those fields whose corresponding bit flags are set to 1:

1. Name (bit 1.8, string)
2. Unknown (bit 1.7, float)
3. Unknown (bit 1.6, float)
4. Unknown (bit 1.5, float)
5. Unknown (bit 1.4, float)
6. Fleet? (bit 1.3, int)
7. Hull ID (bit 1.2, int)
8. X position (bit 1.1, float)
9. Y position (bit 2.8, float)
10. Z position (bit 2.7, float)
11. Unknown (bit 2.6, float)
12. Steering? (bit 2.5, float)
13. Heading (bit 2.4, float)
14. Velocity (bit 2.3, float)
15. Unknown (bit 2.2, byte if bit 1.8 = 1, short otherwise)
16. Unknown (bit 2.1, byte if bit 1.8 = 1, int otherwise)
17. Fore shield max (bit 3.8, float)
18. Fore shield (bit 3.7, float)
19. Aft shield max (bit 3.6, float)
20. Aft shield (bit 3.5, float)
21. Unknown (bit 3.4, bit)
22. Unknown (bit 3.3, bit)
23. Unknown (bits 3.5-3.8 all = 1, short)
24. System damage? (bit 3.2, int)
25. System damage? (bit 3.1, int)
26. System damage? (bit 4.8, int)
27. System damage? (bit 4.7, int)
28. Unused? (bit 4.6, int)
29. Unused? (bit 4.5, int)
30. Unused? (bit 4.4, int)
31. Unused? (bit 4.3, int)
32. Shield frequency A (bit 4.2, float)
33. Shield frequency B (bit 4.1, float)
34. Shield frequency C (bit 5.8, float)
35. Shield frequency D (bit 5.7, float)
36. Shield frequency E (bit 5.6, float)