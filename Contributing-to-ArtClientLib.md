[[Home]] > Contributing to ArtClientLib

Pull requests are welcome, especially those which can fill in any of the gaps in our knowledge of the Artemis protocol. The protocol as currently understood is documented [[here on the wiki|Artemis Packet Protocol]].

# Packet Sniffing
A packet sniffer such as [Wireshark](http://www.wireshark.org/) is useful for inspecting Artemis packets, as they come across the wire. The filter `tcp.dstport == 2010` will show you packets the client sends to the server; `tcp.srcport == 2010` will show you packets the server sends to the client.

Note that values are transmitted in little-endian order, but hex values in Java source are big-endian. For example, the incoming bytes `ef be ad de`, when interpreted as an int, correspond to the Java value `0xdeadbeef`.

## Sniffing Loopback Traffic
It's easier to capture packets with Wireshark when you run the client and the server on separate computers. If you need to run them both on the same machine, you must configure Wireshark to capture on the loopback interface, if available. Windows doesn't provide one, but there are various methods for working around this. The simplest is probably to configure Windows to send local network traffic through the gateway, which can be done with the following command:

```batchfile
route add <your_ip> mask 255.255.255.255 <gateway_ip> metric 1
```

You can find the IP addresses for your computer and the gateway by typing ``ipconfig`` at the command line. Your IP address is located on the line that reads "IPv4 Address." Your gateway's IP address is located on the line that reads "Default Gateway."

You must connect using your machine's IP address. If you use "localhost", Wireshark won't see the traffic. Since local traffic is sent out from your machine through the gateway and back, you'll see each packet twice. Be aware that this may significantly increase traffic on your gateway, so when you're done you'll want to remove the new route with this command:

```batchfile
route delete <your_ip>
```

# Hex Editor
A good hex editor is also useful, especially one which will allow you to select a sequence of bytes and show you various interpretations of them. ([Hex Fiend](http://ridiculousfish.com/hexfiend/) is recommended for Mac users.)

# Utility Classes
The original author of ArtClientLib created several utility classes that you might find useful. Here are his notes on them:

Another disclaimer: most of these are not really stand-alone utilities; I 
modify them as needed before running.

`RawPacketDumper` - As its name implies, if things are just going downhill
and you just want the hex. 

`PacketDemystifier` - Uses some black magic and educated guessing to attempt
to simplify the process of extrapolating what types of fields (IE: int, byte,
float, etc.) are where in a packet. Not perfect, and not very fancy (sorry,
no machine learning here!) but proved quite helpful in the transition from
1.661 to 1.700.

`test.ObjectParsingTests` - A JUnit test to make sure the 
packet parsing works as expected for all packets seen so far. If you get
a crash, it should dump the raw packet out; throw it in the appropriate
test here, and get to work! Note that any or all of these could become
invalid with new releases.

`util.ObjectParser` - Super helpful and flexible class for parsing raw packet
data into actual usable stuff. It's not very well-documented, and some of the 
terminology may be strange or misleading---it's based off my initial
assumptions, and I never felt a need to change the terms after I got a better
grasp of the packet structures---so check out the many many usages in just
about any of the incoming packets.

`net.PacketParser` - Reads in raw bytes and spits out `ArtemisPacket`s. If
you create a new packet type, you'll have to parse it out in here. This is
one of those bits of code that's very legacy and not pretty, but I haven't
had the time or drive to make it better; it works well enough for now. 
This class also has a bunch of static util methods for extracting 
little-endian (Lend) numbers from raw bytes, as well as going the other way.
For reading, though, you will probably want to be using `ObjectParser`.