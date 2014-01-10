[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > BeamFiredPacket

_Packet type:_ ``0xb83fd2c4``, _direction:_ in

Notifies the client that beam weapon has been fired.
?? - (RJudge) Made notes of observed values in the unknown fields in one game.

# Payload
# Unknown (int)
  ??Possibly some sort of sequence number.  Observed a game where number started at 1084 and incremented by 1 to 1376, with some numbers skipped.

# Unknown (int)
  ?? Possibly a boolean type.  Observed only values of zero and 1.

# Unknown (int)
  ?? observed only values of 1200 and 100.

# Unknown (int)
 ?? observed only values of zero and 1.

# Unknown (int)
 ?? observed values only of 1 and 4.

# Unknown (int)
 ?? observed values only of 1 and 4.

# Origin object ID (int)
The ID of the object which fired the beam.

# Target object ID (int)
The ID of the object which was struck by the beam.

# Unknown (int)
  ?? observed values suggest this may be a float type.  I believe this is possibly related to manual beams.

# Unknown (int)
 ?? observed values suggest this may be a float type.  I believe this is possibly related to manual beams.

# Unknown (int)
 ?? observed values suggest this may be a float type.  I believe this is possibly related to manual beams.

# Unknown (int)
 ??observed only zero and 1--and possibly seems related to manual beams.