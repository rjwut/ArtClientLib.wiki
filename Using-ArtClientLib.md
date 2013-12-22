[[Home]] > Using ArtClientLib

Here's a very simple example of connecting to an Artemis server:

### Version 2.0.0 Beta
```java
ArtemisNetworkInterface server = new ThreadedArtemisNetworkInterface(host, port);
server.addOnPacketListener(new OnPacketListener() {
  @Override
  public void onPacket(ArtemisPacket pkt) {
    System.out.println(pkt);
  }
});
server.start();
server.send(new SetStationPacket(StationType.SCIENCE, true));
server.send(new ReadyPacket());
```

### Current Development Version
```java
ArtemisNetworkInterface server = new ThreadedArtemisNetworkInterface(host, port);
server.addPacketListener(new Object() {
  @PacketListener
  @Override
  public void onPacket(ArtemisPacket pkt) {
    System.out.println(pkt);
  }
});
server.start();
server.send(new SetStationPacket(BridgeStation.SCIENCE, true));
server.send(new ReadyPacket());
```

First, create the object that is used to communicate with the server. The `ThreadedArtemisNetworkInterface` class manages two threads, one of which listens to incoming packets from the server, while the other sends packets you give it to the server. You must provide it with a host (either a hostname or an IP address) and a port. By default, Artemis servers listen for connections on port 2010, but this can be changed in the Artemis .ini file.

Next, add one or more listeners. These are objects which will be notified of incoming packets from the server. In the version 2.0.0 beta release, this was done by making the listener implement the `OnPacketListener` interface, then passing it into the `addOnPacketListener()` method.

The current development version has replaced this with a more sophisticated mechanism. Now you pass any `Object` you want into the `addPacketListener()` method (note the different name), and annotate one or more of its methods with the `@PacketListener` annotation. These methods must be public, return `void`, and have exactly one argument which is of type `ArtemisPacket` or any of its subtypes. (A listener method will only be notified of packets that are assignable to its argument's type.)

The examples above simply print every packet they receive to `System.out`.

Third, invoke the `start()` method to connect to the Artemis server and start listening for incoming packets. The `start()` method returns immediately; it simply kicks off the send and receive threads.

To send packets to the Artemis server, construct an instance of the appropriate subclass of `BaseArtemisPacket`, then pass it into the `send()` method.

To disconnect from the Artemis server, invoke the `stop()` method. Make sure you do this so that the send and receive threads will be terminated; otherwise, your application won't stop.