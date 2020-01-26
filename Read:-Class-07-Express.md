# Express Routing
### Event-driven system
* app.get('/thing', (req,res) => {})
* This is the same pattern we see in Vanilla JS, jQuery
* ‘When a get event happens in our server, on “/thing”, run this function…’

### The Request Object
* (req,..)
* /:parameters
* app.get('/api/:thing',...) = req.params.thing
* Query Strings
* http://server/route?ball=round = req.query.ball

### The Response Object
* (..., res)
* Responsible for sending data back to the browser
* Has methods like send() and status() that Express uses to format the output to the browser properly 
* Sends Headers : Cookies , Status Codes


# Express Middleware
* A series of functions that the request “goes through”
* Each function receives request, response and next as parameters
* Types of middleware: Application and Route

### Application Middleware
* Error Handling
* Bringing in other routes
* Applies Defaults
* JSON, Body and Form Parsing
* Runs on every request

### Route Middleware
* Dealing with specific things for a route
* Generally, things many routes would participate in


# CRUD Operations with REST and Express
1. CREATE :app.post('/resource')
2. READ : app.get('/resource')
3. UPDATE : app.put('/resource/:id')
4. DESTROY : app.get('/resource/:id')

### Server Testing
* Generally, avoid starting the actual server for testing
* Instead, export your server as a module in a library
* Then, you can use supertest to run your tests

* Additionally, you can wrap superagent in a module (the demo code created an agent.js module that does this) 👍 
1. Doing this, allows you set up a “mock” of this new agent module
2. Create a folder called __mocks__ where the agent.js file is with an agent.js file in it
3. When you invoke jest.mock() on the agent file in your test, jest is smart enough to use that mocks version instead of the real one
4. Why is this cool? We can 100% fake every call to the API. Again – you don’t want your tests of the web server to be dependent on the API running, so mock (fake) it, so that you are testing only the interface to the API, not the actual data
5. You test the data/veracity of the API when you write your API tests, not web server tests…

### Test Pyramid 
### _Server Testing crosses boundaries_
1. Units: Server Internal Functions:Mock any integrations (like data fetching)
2. Integration: How it connects to other services :Really connect to other services (hard dependencies)
3. Acceptance :The server might be a dependency of some other test


