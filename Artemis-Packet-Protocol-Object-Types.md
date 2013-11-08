When a packet needs to refer to a type of object in Artemis, it uses the following codes stored as a byte:
* ``0x00``: unknown
* ``0x01``: player ship
* ``0x02``: weapons bridge station
* ``0x03``: engineering bridge station
* ``0x04``: enemy ship
* ``0x05``: space station? (was civilian ship in Artemis 1.7)
* ``0x06``: civilian ship? (was space station in Artemis 1.7)
* ``0x07``: mine
* ``0x08``: anomaly?
* ``0x09``: unused?
* ``0x0a``: nebula
* ``0x0b``: torpedo
* ``0x0c``: black hole
* ``0x0d``: asteroid
* ``0x0e``: generic mesh? (unsure what this is for)
* ``0x0f``: monster?
* ``0x10``: whale?