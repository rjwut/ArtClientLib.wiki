[[Home]] > Using ArtClientLib

# Sample Client
This simple application connects to an Artemis server as a science console and prints out information on every packet it receives:

```java
import java.io.IOException;

import net.dhleong.acl.enums.Console;
import net.dhleong.acl.iface.ArtemisNetworkInterface;
import net.dhleong.acl.iface.ConnectionSuccessEvent;
import net.dhleong.acl.iface.DisconnectEvent;
import net.dhleong.acl.iface.Listener;
import net.dhleong.acl.iface.ThreadedArtemisNetworkInterface;
import net.dhleong.acl.protocol.ArtemisPacket;
import net.dhleong.acl.protocol.core.setup.ReadyPacket;
import net.dhleong.acl.protocol.core.setup.SetConsolePacket;

public class ClientDemo {
	public static void main(String[] args) {
		if (args.length == 0) {
			System.out.println("Usage: ClientDemo {host} [port]");
			return;
		}

		String host = args[0];
		int port = args.length > 1 ? Integer.parseInt(args[1]) : 2010;

		try {
			new ClientDemo(host, port);
		} catch (IOException ex) {
			ex.printStackTrace();
		}
	}

	private ArtemisNetworkInterface server;

	public ClientDemo(String host, int port) throws IOException {
		server = new ThreadedArtemisNetworkInterface(host, port);
		server.addListener(this);
		server.start();
	}

	@Listener
	public void onConnectSuccess(ConnectionSuccessEvent event) {
		server.send(new SetConsolePacket(Console.SCIENCE, true));
		server.send(new ReadyPacket());
	}

	@Listener
	public void onPacket(ArtemisPacket pkt) {
		System.out.println(pkt);
	}

	@Listener
	public void onDisconnect(DisconnectEvent event) {
		System.out.println("Disconnected: " + event.getCause());
	}
}
```

# Connecting to an Artemis Server
## Step 1: Construct a `ThreadedArtemisNetworkInterface` object
This object is responsible for managing the connection to the Artemis server. You must provide the constructor with the host/IP address and port to which it should connect. (By default, Artemis servers listen for connections on port 2010, but this can be changed in the Artemis .ini file.) On construction, it will attempt to connect, throwing an `IOException` if it fails.

## Step 2: Add event listeners
Next, you must add one or more event listeners to the `ThreadedArtemisNetworkInterface` object via the `addListener()` method. Event listeners are objects which ArtClientLib will notify when certain events occur. An event listener can be any `Object` which has one or more methods marked with the `@Listener` annotation. A listener method must be `public`, return `void`, and have exactly one argument of type `ConnectionEvent`, `ArtemisPacket`, or any subtype of either. Listener methods are invoked by ArtClientLib when the corresponding event occurs. For example, if you create a listener method whose argument type is `CommsIncomingPacket`, that method will be invoked every time the COMMs console receives a text message.

One important event to listen for is the `ConnectionSuccessEvent`. You shouldn't attempt to send any packets to the server before you receive this event. This may also a good time to send a `SetShipPacket` and a `SetConsolePacket`.

It's also likely that you'll want to know when the connection to the server is lost; listening for `DisconnectEvent` will handle that.

## Step 3: Start the network interface
Once your listeners are registered, invoke `start()` on the `ThreadedArtemisNetworkInterface` object. This spins up two `Thread`s, one to receive and parse incoming packets, and one to send packets. Once you invoke `start()`, your listeners will start receiving events.

## Step 4: Send packets in response to events
As your listeners receive events, you will inevitably want to send packets back to the Artemis server.
To send packets to the Artemis server, construct an instance of the appropriate subclass of `ArtemisPacket`, then pass it into the `ThreadedArtemisNetworkInterface.send()` method. For example, to fire a torpedo, construct a `FireTubePacket` and `send()` it.

## Step 5: Disconnect
To disconnect from the Artemis server, invoke the `ThreadedArtemisNetworkInterface.stop()` method. Make sure you do this so that the send and receive threads will be terminated; otherwise, your application won't stop.