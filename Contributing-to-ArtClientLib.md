[[Home]] > Contributing to ArtClientLib

Pull requests are welcome, especially those which can fill in any of the gaps in our knowledge of the Artemis protocol. The protocol as currently understood is documented [here](https://artemis-nerds.github.io/protocol-docs).

# Packet Sniffing
A packet sniffer such as [Wireshark](http://www.wireshark.org/) is useful for inspecting Artemis packets, as they come across the wire. The filter `tcp dst port 2010` will show you packets the client sends to the server; `tcp src port 2010` will show you packets the server sends to the client.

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