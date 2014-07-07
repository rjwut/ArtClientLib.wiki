[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > DifficultyPacket

_Packet type:_ ``0x3de66711``, _direction:_ in

Informs clients of the difficulty level when starting or connecting to a game.

# Payload
## Difficulty (int)
The difficulty level (a value from 1 to 11)

## Game type (int)
A value indicating the type of game. Applies only to solo and co-op games, field is present but value is undefined for PvP and scripted games. See [[Enumerations|Artemis Packet Protocol: Enumerations]], Game type.