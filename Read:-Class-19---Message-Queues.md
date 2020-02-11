# Message Queues
### A Queue server runs independently, and is tasked with routing events and messaging between clients.
1. Any connected client can “publish” a message into the server.
2. Any connected client can “subscribe” to receive messages by type.

_* The Queue server has the ability to see which clients are connected, to which Queues they are attached and further, to which events they are subscribed._
_* The Queue server is tasked with receiving any published message and then distributing it out to all connected and subscribed clients._
_* It must further ensure that subscribed clients can “catch up” and pull down any messages that they might have missed during a period of disconnection with the server_

## What is a message?
### A message is a package of information, categorized by queue and event
1. queue : Which general bucket does this message belong

2. event : What event has happened

3. payload : data associated with the event


## Real-Time vs Queued Messaging
_In some cases, messages are simply brokered by the server. They come in, are processed and are immediately broadcast out to subscribers. Should a subscriber at any point lose connection with the server, any messages broadcast by the server will clearly be missed by the client. These are known as “Real Time” messaging systems._

_A true “Queue” will keep track of the delivery status of every event/message. Any broadcast that is not received by a subscriber will remain “in the queue” until it can be delivered. In this type of systems, rather than a broadcasting of messages, clients will likely “poll” the server to retrieve any messages “in the queue” for them, on their own timeline/schedule._

/************************************************************/
# Namespaces
### * Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.
### * This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.

### Default namespace
We call the default namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default.

### Custom namespaces
* To set up a custom namespace, you can call the of function on the server-side:
* On the client side, you tell Socket.IO client to connect to that namespace:
* **Important note:** The namespace is an implementation detail of the Socket.IO protocol, and is not related to the actual URL of the underlying transport, which defaults to /socket.io/….

## Rooms
Within each namespace, you can also define arbitrary channels that sockets can join and leave.

### Joining and leaving
* You can call join to subscribe the socket to a given channel:
* And then simply use to or in (they are the same) when broadcasting or emitting:
* To leave a channel you call leave in the same fashion as join. Both methods are asynchronous and accept a callback argument.


### Default room
_Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id._

### Disconnection
_Upon disconnection, sockets leave all the channels they were part of automatically, and no special teardown is needed on your part._


**Note:** _The following events are reserved and should not be used as event names by your application:_
* _error_

* _connect_

* _disconnect_

* _disconnecting_

* _newListener_

* _removeListener_

* _ping_

* _pong_





























