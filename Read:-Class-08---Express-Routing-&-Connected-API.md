# Routing 
### Routing refers to how an application’s endpoints (URIs) respond to client requests.

* You define routing using methods of the Express app object that correspond to HTTP methods.
* You can also use app.all() to handle all HTTP methods and app.use() to specify middleware as the callback function (See Using middleware for details).
* These routing methods specify a callback function (sometimes called “handler functions”) called when the application receives a request to the specified route (endpoint) and HTTP method.
* In other words, the application “listens” for requests that match the specified route(s) and method(s), and when it detects a match, it calls the specified callback function.
* the routing methods can have more than one callback function as arguments. With multiple callback functions, it is important to provide next as an argument to the callback function and then call next() within the body of the function to hand off control to the next callback.

## Route methods
A route method is derived from one of the HTTP methods, and is attached to an instance of the express class.

## Route paths
* Route paths, in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings, string patterns, or regular expressions.
* he characters ?, +, *, and () are subsets of their regular expression counterparts. The hyphen (-) and the dot (.) are interpreted literally by string-based paths.

## Route parameters
Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.

## Route handlers
You can provide multiple callback functions that behave like middleware to handle a request. The only exception is that these callbacks might invoke next('route') to bypass the remaining route callbacks. You can use this mechanism to impose pre-conditions on a route, then pass control to subsequent routes if there’s no reason to proceed with the current route.


## Response methods
res.download()	     Prompt a file to be downloaded.
res.end()	     End the response process.
res.json()	     Send a JSON response.
res.jsonp()	     Send a JSON response with JSONP support.
res.redirect()	     Redirect a request.
res.render()	     Render a view template.
res.send()	     Send a response of various types.
res.sendFile()	     Send a file as an octet stream.
res.sendStatus()     Set the response status code and send its string representation as the response body.

### app.route()
You can create chainable route handlers for a route path by using app.route(). Because the path is specified at a single location, creating modular routes is helpful, as is reducing redundancy and typos.

### express.Router
Use the express.Router class to create modular, mountable route handlers. A Router instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”.










