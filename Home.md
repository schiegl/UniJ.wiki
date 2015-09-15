## Get UniJ!

There is a server and a client available. The server is written in Java and the client in JavaScript.

You can get all them in the [releases](https://github.com/tepf/UniJ/releases). And after I learn how Maven repositories work there will be one.

## Code Examples

The code is fairly similar between the Java server and the JavaScript client as they are intended to be equal when communicating.

#### Importing UniJ

Java
```java
import unij.UniJ;
```

JavaScript
```javascript
// In the browser while being hosted by the UniJ server
<script type="application/javascript" src="unij-client-browser-X.X.X.js"></script>

// In Node.js
// First make sure you have the module "ws" which adds WebSocket support
// You can install it with npm in your directory
npm install --save ws

// Then require it and tell it the address from the UniJ Server
// If you're using it locally then it is probably "ws://localhost:7777"
var UniJ = require("./unij-client-nodejs-X.X.X.js")("ws://serveraddress:andPortProbably");
```

#### Adding a procedure

Java

```java
// Class that contains the methods you want to expose
public class MyClass {
    // Annotation is only needed when using the annotated way
    @Procedure("getABigDecimal")
    public BigDecimal getABigDecimal(BigDecimal num) {
        // ... some code
    }
}

// Annotated way
UniJ.addProcedure(new MyClass());

// or manual way
UniJ.addProcedure("getABigDecimal", new MyClass(), MyClass.getMethod("getABigDecimal", BigDecimal.class));
```

JavaScript
```javascript
// The lambda way
UniJ.addProcedure("name", (param) => doSomething(param));
// or the old way
UniJ.addProcedure("name", function(param) { doSomething(param); });
```


#### Removing a procedure

Java
```java
UniJ.removeProcedure("name");
```

JavaScript
```javascript
UniJ.removeProcedure("name");
```

#### Executing a remote procedure

Java
```java
// You can put in as many parameters as you want, no matter which type
// You need to know the name of the client (needs to be set on the client side)
UniJ.execute("nameOfClient", "nameOfProcedure", "param1", param2, 3);

// Same as above, but for all connected clients
UniJ.executeAll("nameOfProcedure", "param1", param2, 3);
```

JavaScript
```javascript
// Execute a procedure on the server
UniJ.execute("nameOfProcedure", "param1", param2, 3);
```

#### Various settings

Java
```java
// Set the ports of the UniJ server
UniJ.setPort(42);
UniJ.setSecurePort(69);

// If you want to host JavaScript client or any other files
UniJ.hostFilesIn("src/main/resoures");

// "localhost" will make the server only on your local computer available
UniJ.setHostName("localhost");
```

JavaScript
```javascript
// So the server can then talk to you specifically
// Has to happen after the client connected to the server (i.e. inside UniJ.onReady())
UniJ.setClientName("name");
```

#### Starting UniJ

Java
```java
// Start the server
UniJ.start();
```

JavaScript
```javascript
// Wait until client is connected to server
UniJ.onReady(function() {
    // your code
});
```

#### Starting the application

Java
```java
// If you use the standalone .jar and it is in the same folder as your Main class
// otherwise just add the path
javac -cp UniJ-X.X.X.jar Main.java
java -cp .:UniJ-X.X.X.jar Main

// If you use Maven/Gradle or an IDE then you probably know
```

JavaScript
```javascript
// In the browser just type in the address of the server
// If you're local with default settings, it is likely to be "localhost:7777"

// In Node.js
node yourFile.js
```

## Full Example

There is a also a [full example](https://github.com/tepf/UniJ/blob/master/src/main/java/example/LittleExample.java) available in the project which you can take a look at.