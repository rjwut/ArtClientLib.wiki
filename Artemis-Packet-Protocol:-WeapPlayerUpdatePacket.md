[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > WeapPlayerUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x02``, _direction:_ in

Weapons-related player status updates.

This packet is received only at the Weapons console. Any other stations do *not* get updates about the torpedo tube status.

# Payload

## Object type (byte)
Always ``0x02`` (weapons bridge station).

## Object ID (int)
A unique identifier assigned to this object.

## Bit field (3 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bits in this bit field to which it corresponds.)

## Ordnance counts (bits 1.1-1.4, array)
This array contains up to four byte elements. Each element gives how many of a particular ordinance are stored on the ship, in the following order: homing missiles, nukes, mines, EMPs.

## Unknown (bit 1.5, byte)

## Tube (un)load times (bits 1.6-2.3, array)
This array contains up to six float elements. Each element gives the (un)load time for the corresponding tube. This field should be ignored (even when present) if the tube's status is not loading or unloading.

## Tube status (bits 2.4-3.1, array)
This array contains up to six byte elements. Each element indicates the occupation status of each tube, corresponding to the tube status values on the [[Enumerations|Artemis Packet Protocol: Enumerations]] page.

## Tube contents (bits 3.2-3.7, array)
This array contains up to six byte elements. Each element indicates the type of ordnance in each tube. If the tube's status is unloaded, the tube is empty, and this field should be ignored even when present. Otherwise, the value corresponds to the ordnance values on the [[Enumerations|Artemis Packet Protocol: Enumerations]] page.