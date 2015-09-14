UniJ allows for secure SSL encrypted connections between the server and the clients.

***Note:*** *Secure connections do not work with the Node.js client as of yet.*

## Enable secure connections in uniJ

### Create an SSL Encryption Key

There are a number of good tutorials on how to create SSL keys, so I won't try to destroy that state.

Here is one I like: [Create a SSL Encryption Key with Java's keytool](https://access.redhat.com/documentation/en-US/JBoss_Enterprise_Application_Platform/6/html/Administration_and_Configuration_Guide/Generate_a_SSL_Encryption_Key_and_Certificate.html)

Notice: If you self-sign your key then browsers will give a warning (it'll disappear if you make an exception)

### Start a secure server in uniJ

The hard part is already over. Now you can pass the key, do some settings and start the server
```java
// The path is relative from your project directory
System.setProperty("unij.keystore.path", "path/to/keystore");
System.setProperty("unij.keystore.password", "password");

// Optionally if you have a key manager
System.setProperty("unij.keymanager.password", "password");

// Default = 7778
UniJ.setSecurePort(42);

// Access only from local computer
UniJ.setHostName("localhost");

// And like always...
UniJ.start();
```
Clients will now be redirected to *https://* and *wss://* connections.

## Conclusion

You should always take the word "security" with a grain of salt. Especially if this wiki article is all the information you've got so far. There are many considerations to make and even then there is no guarantee. Therefore I strongly encourage you to read up on encryption and web application security if you plan to setup UniJ in a hostile environment like the *internet*. However if you run UniJ locally and trust your computer, there will be no need for encryption.

***Disclaimer:*** *No one in the right mind would consider me a security expert. Therefore, if your application handles very sensitive information you should inspect uniJ's source code and verify the robustness of the implementation yourself.*
