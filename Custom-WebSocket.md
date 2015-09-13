If the standard uniJ socket is not enough and you need that extra performance or connectivity then you can easily add your own custom WebSocket implementation to uniJ.

## Creating a WebSocket class

UniJ uses the interface driven approach to the [JSR 356 WebSocket Java API](https://docs.oracle.com/javaee/7/api/javax/websocket/package-summary.html).

Creating a WebSocket is very simple. Just create a class that extends `javax.websocket.Endpoint` and add a `javax.websocket.MessageHandler` to it.

Here is a how such a class could look like (`Endpoint` in `MessageHandler` one class):

```java
import javax.websocket.*;

public class CustomWebSocket extends Endpoint implements MessageHandler.Whole<String>{

	public CustomWebSocket() {
	    // do some special initialization
	}

	/**
	 * Invoke whenever a client connects to the WebSocket
	 *
	 * @param session   A client connection session
	 * @param config    Contains information about the endpoint
	 */

	@Override
	public void onOpen(Session session, EndpointConfig config) {
		System.out.println("Client just connected");
		session.setMaxIdleTimeout(10000);
		// In this class Endpoint and Messagehandler are combined
		session.addMessageHandler(this);

        // Add the client to some list
		MyClientsClass.add(session.getAsyncRemote());
	}

	/**
	 * Invoke when messages from WebSocket clients arrive
	 *
	 * @param message   The message from the client as a string
	 */

	@Override
	public void onMessage(String message) {
	    // process the incoming messages
	    // or just
		System.out.println(message);
	}

	/**
	 * Invoke when a WebSocket client connection has been closed
	 *
	 * @param session   A client connection session
	 * @param reason    The reason for closing
	 */

	@Override
	public void onClose(Session session, CloseReason reason) {
		System.out.println("Client disconnected :(");
		super.onClose(session, reason);
		MyClientsClass.remove(session.getAsyncRemote());
	}

	/**
	 * Invoke when an error happened
	 *
	 * @param session   A client connection session
	 * @param cause     What caused the error
	 */

	@Override
	public void onError(Session session, Throwable cause) {
	    super.onError(session, cause);
	}
}
```
As you can see it is very easy to create a WebSocket. You can create as many as you want and add messagehandlers for all kinds of input. If you expect binary messages then replace `String` with `byte[]` in the `MessageHandler.Whole<String>` declaration and the `onMessage(String message)` method. If you want to send partial messages instead of whole then implement the `MessageHandler.Partial<T>`.

[More info about JSR 356 WebSockets](http://www.oracle.com/technetwork/articles/java/jsr356-1937161.html)

## Adding a WebSocket class to uniJ

Make sure to add it before you start the uniJ server. After that it is as easy as:

```java
UniJ.addCustomWebSocket("/socketAddress", CustomWebSocket.class");
```

Now your WebSocket is reachable under *ws://yourip:port/socketAddress*. If you're running a secure uniJ server then you need the *wss://* protocol instead of *ws://*.

## Sending messages to your clients

Whenever a connection happens `onOpen(Session session, EndpointConfig config)` will be invoked and inside `session` you will find a `remoteEndpoint` (either asynchronous or synchronous/basic) which you can send messages to.

```java
@Override
public void onOpen(Session session, EndpointConfig config) {
    // Get the synchronous client connection
    RemoteEndpoint.Basic client = session.getBasicRemote();
    client.sendText("You just connected to me");
}
```

You can collect all your clients in some place and send messages to them collectively or individually. Or do it all inside your CustomWebSocket class.
