[[Home]] > Using ArtClientLib

Here's a very simple example of connecting to an Artemis server:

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

1. Create the object that is used to communicate with the server. The `ThreadedArtemisNetworkInterface` class kicks off two threads, one of which listens to incoming packets from the server, while the other sends packets you give it to the server. You must provide it with a host (either a hostname or an IP address) and a port. By default, Artemis servers listen for connections on port 2010, but this can be changed in the Artemis .ini file.
2. Add one or more listeners. These are objects which will be notified of incoming packets from the server, and must implement the `OnPacketListener` interface. The example above simply prints every packet it receives to `System.out`.
3. Invoke the `start()` method to connect to the Artemis server and start listening for incoming packets.
4. To send packets to the Artemis server, construct an instance of the appropriate subclass of `BaseArtemisPacket`, then pass it into the `send()` method.
5. To disconnect from the Artemis server, invoke the `stop()` method.