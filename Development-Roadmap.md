[[Home]] > Development Roadmap

This page outlines the current plans for future improvements to ArtClientLib.

# Phase I: Artemis 2 compatibility
_Make ArtClientLib compatible with Artemis 2. Break backwards compatibility only when needed to accurately reflect changes to the protocol._
* **[DONE]** Replace "action" and "args" values with a variable-length bit field object, using enums to represent the bits.
* **[IN PROGRESS]** Create classes for the new packets in the Artemis protocol, and update existing classes to reflect changes.

# Phase II: Usability, convenience and safety
_Make ArtClientLib easier to use correctly and harder to use incorrectly. Break backwards compatibility as much as needed._
* **[IN PROGRESS]** Create enums for discrete property values to improve code readability and provide compile-time checking; eliminate any remaining "magic numbers."
* Create a consistent mechanism for determining whether a value is unknown.
* Make explicit accessors for packet property values; make member variables private.
* **[IN PROGRESS]** Refactor packet classes where it makes sense to do so. (For example, space whale updates are handled by the GenericUpdatePacket class, but they are quite different. It might be better to have a separate class to handle them.)
* Create a world object repository that makes it easy for developers to store, look up, iterate and update world objects. Developers should be able to easily fetch the player ship, fetch any object by ID, iterate all objects, iterate all objects of a particular type, and update objects from a packet.
* **[DONE]** Make packets aware of their type (server or client), and enforce packet type correctness to catch errors. (A connection to an Artemis server will emit incoming server packets and is sent client packets.)
* Replace the current packet listener mechanism with a more sophisticated one: Create an annotation that marks packet listener methods. Eligible methods must accept a single packet argument and return void. Classes with annotated listener methods need not implement any particular interface. Listener methods will receive only those packets whose types are compatible with the argument's type.

# Phase III: Enabling advanced functionality
_Make ArtClientLib able to act as a "man in the middle" between an Artemis server and a stock client. Enable building and parsing of custom packets._
* Allow connections to clients instead of just servers. A client connection will emit incoming client packets and is sent server packets (the reverse of a server connection).
* Create a mechanism for registering packet matchers. A packet matcher registers itself under one or more packet keys (consisting of the packet type int and, optionally a subtype). When a connection receives a packet, it extracts the type and subtype ints and checks to see if any packet matcher is registered against that key. If so, that matcher is responsible for creating the packet object of the appropriate type. If no matcher is registered to that type, the library creates a basic packet object for packets of unknown types. A standard packet matcher is always included for handling canonical Artemis 2 packets. Packet matchers may themselves contain packet matchers and delegate to them.