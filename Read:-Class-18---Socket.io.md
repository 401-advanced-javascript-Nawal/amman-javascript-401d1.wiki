# Web Sockets
### A communication Protocol which provides bidirectional communication between the Client and the Server over a TCP connection, WebSocket remains open all the time so they allow the real-time data transfer.
### When clients trigger the request to the Server it does not close the connection on receiving the response, it rather persists and waits for Client or server to terminate the request.

# Socket.io
* _It is a library which enables real-time and full duplex communication between the Client and the Web servers._
* _It uses the WebSocket protocol to provide the interface._

**Generally, it is divided into two parts, each of which use WebSockets, but also provide additional functionality such as broadcasting, namespacing, and other means of segmenting connected clients into groups.**
* **Client Side:** it is the library that runs inside the browser
* **Server Side:** It is the library for Node.js

* **Socket.IO enables real-time bidirectional event-based communication. It works on every platform, browser or device, focusing equally on reliability and speed. Socket.IO is built on top of the WebSockets API (Client side) and Node.js. It is one of the most depended upon library on npm (Node Package Manager).**


# Connections
_With TCP, you connect directly to a server with a keep-alive type of connection._
_With Socket.io, you connect to a server over HTTP. The session is “kept alive” through it’s internal use of the WebSocket Protocol, with session information being preserved._

# Messaging
* Standard node events are sent with emit() and received with on() … Socket.io uses the same methodology/terminology.
* In an event driven node app, the entire app is in memory, and (through a common event pool), all parts of your application can emit and hear events, communicating with each other. However, no outside application can participate in these events natively.
* With Socket.io, the entire purpose is to have events shared between ‘disconnected’ participants. Through a mediator (server), clients connect, emit events, and respond to events from the server. 

/********************************************************************************************************************/

# Difference Between WebSocket vs Socket.io
### WebSocket : 
_It is the communication Protocol which provides bidirectional communication between the Client and the Server over a TCP connection, WebSocket remains open all the time so they allow the real-time data transfer. When clients trigger the request to the Server it does not close the connection on receiving the response, it rather persists and waits for Client or server to terminate the request._

### Key features of WebSocket :
* WebSocket helps in real-time communication between the Client and the web server.
* This protocol helps in transforming to cross-platform in a real time world between the server and the client.
* This also enables the business around the world for real-time web application to enhance and to increase the feasibility.
* The major advantage it stands over an HTTP connection that it provides full duplex communication.

### Why do we need WebSocket:
* It provides the full duplex communication which helps in persisting the connection established between the Client and the Web Server.
* It also lives up to the standards and provides the accuracy and efficiency stream events to and from with negligible latency.
* WebSocket removes the overhead and reduce complexity.
* It makes real-time communication effortless and efficient.

### Socket.IO:
_It is a library which enables real-time and full duplex communication between the Client and the Web servers. It uses the WebSocket protocol to provide the interface. Generally, it is divided into two parts, both WebSocket vs Socket.io are event-driven libraries_
* Client Side: it is the library that runs inside the browser
* Server Side: It is the library for Node.js

### Key features of Socket.IO:
* It helps in broadcasting to multiple sockets at a time and handles the connection transparently.
* It works on all platform, server or device ensuring the equality, reliability, and speed.
* It automatically upgrades the requirement to WebSocket if needed.
* It is a custom real-time transport protocol implementation on top of other protocols.
* It requires both libraries to be used Client side as well as a server-side library.
* IO works on work-based events. there are some reserved events which can be accessed using the Socket on server side like Connect, message, Disconnect, Ping and Reconnect.
* There are some Client based reserved events like Connect, connect- error, connect-timeout and Reconnect etc.

### Why do we need Socket.IO:
* I handle all the degradation of your technical alternatives to get full duplex communication in real time.
* It also handles the various support level and the inconsistencies from the browser.
* It also gives the additional feature room support for basic publish infrastructure and thinks like automatic reconnect.
* Currently, AFAIK is the most used one and easier to help with vanilla web sockets.




















