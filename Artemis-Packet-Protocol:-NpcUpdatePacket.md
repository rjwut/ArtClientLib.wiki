[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > NpcUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x05`` (was subtype ``0x04`` prior to 2.1.5), _direction:_ in

Provides updates on NPC ship status.

# Payload
The payload consists of an array of ship entries, followed by four null (``0x00``) bytes. Since the first byte of each ship is always ``0x05`` (``0x04`` prior to 2.1.5), you'll know you've reached the end when you read the first byte and get ``0x00`` instead. The fields for each ship entry are in the following order:

## Object type (byte)
Always ``0x05`` (other ship), or ``0x04`` prior to 2.1.5.

## Object ID (int)
A unique identifier assigned to the object.

## Bit field (6 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Name (bit 1.1, string)
Name assigned to the enemy vessel.

## Throttle (bit 1.2, float)
Values range from 0 (all stop) to 1 (full speed).

## Rudder (bit 1.3, float)
Values range from 0 (full to port/left), 0.5 (rudder amidships), to 1 (full to starboard/right).

## Max impulse (bit 1.4, float)

## Max turn rate (bit 1.5, float)

## Friend/Enemy? (bit 1.6, int)
This field appears to be ``0x00`` for friendly ships and ``0x01`` for hostile ships. This only works for solo and co-op games; in PvP and scripted games, this field is always set to ``0x01``, regardless of whether an NPC ship is hostile or not.

## Ship type (bit 1.7, int)
Indicates what type of ship this is. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## X position (bit 1.8, float)

## Y position (bit 2.1, float)

## Z position (bit 2.2, float)

## Pitch (bit 2.3, float)

## Roll (bit 2.4, float)

## Heading (bit 2.5, float)

## Velocity (bit 2.6, float)

## Surrender (bit 2.7, byte)
 1 if the ship has surrendered.

## Unknown (bit 2.8, short)

## Fore shields (bit 3.1, float)

## Fore shields max (bit 3.2, float)

## Aft shields (bit 3.3, float)

## Aft shields max (bit 3.4, float)

## Unknown (bit 3.5, short)

## Fleet number (bit 3.6, byte)
Corresponds to the fleet number, as would be set in a mission file.

## Elite abilities (bit 3.7, int)
Contains a bit field describing the elite abilities this ship has (see [[Enumerations|Artemis Packet Protocol: Enumerations]]: Elite abilities). _Note: This seems to be completely accurate for ships that have elite abilities, but ships that don't still seem to have some bits enabled on this field, when one would expect that all bits should be off._

## Active elite abilities (bit 3.8, int)
Contains a bit field describing the elite abilities that are currently active on this ship (see [[Enumerations|Artemis Packet Protocol: Enumerations]]: Elite abilities).

## Scanned? (bit 4.1, int)

## Side? (bit 4.2, int)
This field appears to contain a different value for each side in the conflict. Ships with the same value will be friendly to each other.

## Unknown (bit 4.3, int)

## Unknown (bit 4.4, byte)

## Unknown (bit 4.5, byte)

## Unknown (bit 4.6, byte)

## Unknown (bit 4.7, byte)

## Unknown (bit 4.8, float)
Observed values of 0.0 and -100000.0 .

## Unknown (bit 5.1, int)

## Unknown (bit 5.2, int)

## System damage (bits 5.3 - 6.2, float array)
An array of float values. Each active bit represents a single ship system (see [[Enumerations|Artemis Packet Protocol: Enumerations]]: Ship systems). A system with a damage value of 0.0 is undamaged; a higher value (up to 1.0) means the system is damaged. In the stock client, damaged systems can be seen via the science console. Barring further damage or actions by a custom script, damage values gradually decrease as the ship is repaired, until it returns to 0.0.

## Shield frequency A (bit 6.3, float)

## Shield frequency B (bit 6.4, float)

## Shield frequency C (bit 6.5, float)

## Shield frequency D (bit 6.6, float)

## Shield frequency E (bit 6.7, float)