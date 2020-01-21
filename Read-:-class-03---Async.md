# Javascript Runtime

* There are many Javascript runtimes. V8 is the name of the runtime used in the Chrome web browser and in Node.js.


## Hoisting
1. In Javascript, variable and function declarations get “hoisted” to top of your code before it runs. 
2. When the Javascript runtime executes your code, it first reorganizes what you have written so that all variable and function definitions are at the top of their current function scope. 
3. Developers that are new to Javascript often find hoisting strange, but it is a feature of the language that cannot be disabled. 
4. Learn to use hoisting as a tool!

## The Call Stack
1. In Javascript, every synchronous function that is called is pushed onto a stack in V8.
2. The function on top of the stack is always the function that is currently executing. 
3. When the function that is running returns it is “popped” off a stack. This stack is referred to as a Call Stack. 
4. V8 has a single Call Stack, therefor only one function can be running at a time. 
5. The Call Stack is always printed to the screen when an error is thrown, which helps developers to trace where errors have occurred in their code.

## The Callback Queue
* When an asynchronous function called “foo” is invoked, it is pushed onto the V8 call stack. 
* Then “foo” makes a call to a browser/Node.js API and passes on a callback. 
* Then the “foo” function returns and is popped off of the call stack, and V8 keeps on executing synchronous code. 

### Meanwhile, the external browser/Node.js API is still running. Once the external API has completed it’s task, it will pass any results into the callback and enqueue the callback on V8’s callback queue. Functions stored on the callback queue are not executing, they are only waiting to be put onto the call stack.

## The Event Loop
### The event loop is in charge of dequeueing callbacks from the V8 callback queue and pushing them on to the call stack. It has one rule for doing this. It will only push a callback on to the call stack if it is empty.

## Javascript Callback Pattern
* Node.js made the decision to have all asynchronous events be handled using error first callbacks. 
* The main advantage of this is that all asynchronous methods have a consistent interface. 
* This means that when you are working with asynchronous Node.js code, you can always assume how the callback is going to be formatted, making your life as a developer much easier!

## Javascript Promise Pattern (promises)
### Promises are one way to manage Asynchronous actions. Like a callback, a promise allows you to execute some code and “move on”, allowing for that code to take as long as it needs to run. Unlike a callback, the syntax of a promise feels and reads a bit more “inline” …

## File System I/O
* The Node.js fs module gives Node.js programmer’s the ability to perform file system operations. 
* The fs module has the ability to Create, Read, Update, and Delete files using many different methods. 
* Most methods on the fs module have synchronous and asynchronous implementations. Synchronous methods end in Sync, like fs.readFileSync, and asynchronous method’s lack the word Sync in their names, like fs.readFile. 
* This naming pattern is true across all of the built-in Node.js modules. 
* Synchronous methods block Javascript from executing further code until they finish. 
* This can be a huge drawback, therefor synchronous methods are rarely used in web server development.

## Buffer
* Buffers are Node.js built-in constructors for working with binary data, also called raw data. Buffer is a global constructor in NodeJs. 
* When reading from the filesystem, network, or elsewhere data is usually presented to the developer in the form of a buffer. 
* Buffers are an array of bytes, with many useful methods for reading and writing data. 
* The data in buffers can be decoded as integers, floating-point numbers, and strings.

## Asynchronous Testing
Testing frameworks like MochaJS, Jasmine, and Jest support testing asynchronous code by giving us a callback to invoke when our assertions are done. Tests have two seconds to call a done callback before a timeout error occurs. The testing frameworks will treat any value passed into the done callback as an error.

## Mock Testing

* When testing outside functionality (such as a server, database, or a filesystem), it’s customary to “mock” that functionality rather than use the real thing.

* Your tests should never pass or fail as a result of a failure or unavailability of an external system.
* e.g. If you are testing a function that processes the JSON that it gets from a remote API, your test should be focused on it properly processing data, not the availability of that data











