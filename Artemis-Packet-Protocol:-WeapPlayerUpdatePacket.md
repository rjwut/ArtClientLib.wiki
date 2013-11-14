[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > WeapPlayerUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x02``, _direction:_ in

Weapons-related player status updates.

# Payload

## Object type (byte)
Always ``0x02`` (weapons bridge station).

## Object ID (byte)
A unique identifier assigned to this object.

## Bit field (3 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. Each byte represents a particular category, and each bit represents a system within that category:

Byte 1:

1. Tube 3 (un)load time
2. Tube 2 (un)load time
3. Tube 1 (un)load time
4. unknown
5. ECMs
6. Mines
7. Nukes
8. Homing missiles

Byte 2:

1. Tube 5 in use
2. Tube 4 in use
3. Tube 3 in use
4. Tube 2 in use
5. Tube 1 in use
6. Tube 6 (un)load time
7. Tube 5 (un)load time
8. Tube 4 (un)load time

Byte 3:

1. unused
2. Tube 6 content
3. Tube 5 content
4. Tube 4 content
5. Tube 3 content
6. Tube 2 content
7. Tube 1 content
8. Tube 6 in use

### Ordinance counts (bits 1.8-1.5, array)
This array contains four byte elements. Each element gives how many of a particular ordinance are stored on the ship, in the following order: homing missiles, nukes, mines, ECMs.

### Unknown (bit 1.4, byte)

### Tube (un)load times (bits 1.3-2.6, array)
This array contains six float elements. Each element gives the (un)load time for the corresponding tube.

### Tubes in use (bits 2.5-3.8, array)
This array contains six byte elements. Each element indicates the occupation status of each tube. A zero value means the tube is empty, while a value greater than zero indicates the tube is in use. A value less than zero means the tube's state is unknown.

### Tube contents (bits 3.7-3.2, array)
This array contains six byte elements. Each element indicates the type of ordinance in each tube. The value of this field is undefined if the tube's "in use" status is empty or unknown. Otherwise, it corresponds to the ordinance values on the [[Enumerations|Artemis Packet Protocol: Enumerations]] page.