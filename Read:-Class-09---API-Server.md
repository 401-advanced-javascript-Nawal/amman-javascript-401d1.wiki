# Express: Router Parameters
* In Express, we already know that parameters in routes can be read
* We also know that we can run middleware on any route
* We can also run middleware on every request
* Express lets you run middleware only when certain parameters are present and expected, eliminating that choice.

# Sub Documents in Mongoose
* Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents.
* Mongo (all NoSQL Databases, really) are not structured by default.
* Mongoose takes some of that pain away from us as developers and allows us to provide some level of rules and validation around our data models.
* With the addition of “Sub Documents”, Mongoose gives you the ability to take that a step further and use a schema to describe a deeper part of a data model,This can be useful when a document contains potentially a list of other documents. 
* Simply sharing a schema as a sub-document doesn’t bring in or connect the data, it simply uses the schema/rules. It’ll be up to you to manage the actual data.
* Sub Documents are great for supportive data such as comments on a blog post, but they’re not “populated” unless you do this manually.

# Joining Data/Documents in Mongo
* There are definitely other scenarios where you’ll want data to be joined in real time.
* **populate**() is a method we can use in Mongoose to connect 2 collections
_Method _1: physically joining using a reference to another collection
_Method _2: Virtual Population : 
* Create a virtual field in a document pointed to a field in another one.
* In pre('find') you do a collection “on the fly” which can be more efficient than storing the relation.

* **Pre and Post hooks (middleware)**
* Mongoose allows you to inject logic at various points in the lifecycle of a data record.
* User can perform validation, normalization

## Direct Population (References)
### Create a reference column in the collection and then when you save, you need to push() into the reference field with the _id of the referenced document. This results in quicker find() but requires a lot more management on saves, updates, deletes.

## Virtual Joins
### In this example, we create a virtual field in teams called players by connecting them with named fields, and then doing a populate as we find/load documents. This “join” happens in real time, as the records are being processed by Mongoose and can be quite slow, although convenient.


# router.param(name, callback)
_Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. Although name is technically optional, using this method without it is deprecated starting with Express v4.11.0 (see below)._

### The parameters of the callback function are:
1. **req**, the request object.
2. **res**, the response object.
3. **next**, indicating the next middleware function.
4. The value of the name parameter.
5. The name of the parameter.

# Middleware
### Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins.

## Types of Middleware

1. document Middleware : this refers to the document.
2. model Middleware :  is supported for the following model functions. In model middleware functions, this refers to the model.
3. aggregate Middleware : is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.
4. query Middleware : supported for the following Model and Query functions. In query middleware functions, this refers to the query.


### Middleware Functions : 
* Pre middleware functions are executed one after another, when each middleware calls next.
* post middleware are executed after the hooked method and all of its pre middleware have completed.
* If your post hook function takes at least 2 parameters, mongoose will assume the second parameter is a next() function that you will call to trigger the next middleware in the sequence.
* The save() function triggers validate() hooks, because mongoose has a built-in pre('save') hook that calls validate(). This means that all pre('validate') and post('validate') hooks get called before any pre('save') hooks.
* Mongoose has both query and document hooks for remove().






