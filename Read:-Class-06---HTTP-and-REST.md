# HTTP 
### The Hypertext Transfer Protocol (HTTP) is a stateless application-level protocol for distributed, collaborative, hypertext information systems.

* HTTP is used to build distributed, collaborative, hypermedia information systems. HTTP is the foundation for the world wide web.
* Applications built using HTTP subscribe to the client-server computing model. In the client-server computing model a host designed to provide a service is called a server. 
* Clients are hosts that make requests to that service.
* The HTTP specification defines how requests and responses should be formatted, but not what a service should represent.
* HTTP is often associated with serving .html files but is also used to transfer images, videos, .json, .xml, binary executables, and much more.

## HTTP Requests
* A HTTP/1.1 request is formatted in text and transferred using TCP.
* The first line of the request contains the METHOD, URL, and HTTP VERSION.
* The following lines are the request HEADERS.
* Each header is separated by a newline character. 
* A header is a key value pair separated using a colon. 
* Headers containing more than one value separate each value using a semicolon. 
* The header section of the request is terminated with an empty line. An optional body follows the header section.

### HTTP Method
1. GET : Retrieve a resource
2. HEAD : Like GET but headers only
3. POST : Create a resource
4. PUT : Update a resource
5. DELETE : Delete a resource
6. CONNECT : Create TCP/IP tunnel
7. OPTIONS : Returns supported methods for a URL
8. TRACE : Echos retrieved request
9. PATCH : Partial modification of a resource
10. Safe :used for information retrieval and should not change the server state.
11. Idempotent : means if two identical requests are made they should get an identical response
12. Cacheable : means the client should be able to cache the response.

## HTTP Response
* A HTTP/1.1 response is also formatted in text and transferred using TCP. 
* The first line of the response contains the HTTP VERSION, STATUS CODE, and STATUS MESSAGE. 
* The following lines are the request headers and are formatted exactly the same way as the request headers. 
* The header section of the request is terminated with an empty line. An optional body follows the header section.

# REST
### REST is acronym for REpresentational State Transfer. In layman’s terms, is a means by which we can reference, manipulate, and transfer state. Rest uses a common set of methods (called “verbs”) to operate on the state of a resource (“noun”), generally using HTTP as the transfer protocol.

A **“RESTful Endpoint”** is a URI that identifies the resource. When addressed with a proper method, you are able to affect state. In normal terms, this means “Performing CRUD operations over HTTP”

### > _RESTful Endpoint: http://api.server.com/api/v1/people_
* http:// - Protocol/Scheme
* api.server.com - Domain or Server
* /api/v1 - API Endpoint
* /people - The resource (This identifies a collection: all people)
* /people/12345 - A more specific resource: The person with id 12345

### REST Method	
1. GET : Retrieve 1 or More Records
2. POST : Create a new record
3. PUT : Update a record through replacement (Put it back)
4. PATCH : Update a record (just the parts that changed)
5. DESTROY : Remove a record

# REST Documentation (Swagger)
### The standard for documenting REST APIs is with a “live” documentation system: Open API (formerly “Swagger”)

I created an account on Swagger Inspector " Nsuliman"





























