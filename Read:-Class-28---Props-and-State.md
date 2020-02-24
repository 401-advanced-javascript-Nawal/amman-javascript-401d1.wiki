# Forms and Inputs
_* React form elements maintain internal state. Think of React inputs as stateful child components._

_* This means that we must manage the state of inputs through our own stateful component and one way data binding._

_* The creation of a parent component (which we’ll refer to as form-container), manages the state for all child components of the form and passes any necessary state down into it’s inputs through the use of props._

_* Each input has an onChange event that we can handle and use to update our form-container’s state each time the user interacts with an input._

# Props
1. Components accept arbitrary inputs called props. In JSX, props are passed into a component with a syntax that looks like HTML attributes. These are the equivalent of function params.
2. In actuality, props are the name of the object passed into a component constructor and any prop added to a component in the JSX will be accessible as a property on props.
3. After props are passed into the constructors super function, they are available on the context by using this.props.

### Props can be data or functions
**In javascript, we can pass functions around like variables. We’ve been doing this all along (named callback functions in express and jQuery for example). Now we get to really harness that power!**

### One Way Data flow
* State can only be passed from parent component to a child component through the use of props.
* One-way data flow is a way of describing that state can only be passed down the component tree (not up). 
* If a child wants to pass some data to a parent, the parent can pass a function to the child through props and the child may invoke that function and pass it data for the parent to manage.

*-------------------------------------------------------------------------------------------------------------------------------------------------------*

# Understanding React `setState`
* React components can, and often do, have a state. A state can be anything but think of things like whether a user is logged in or not and displaying the correct username based on which account is active. Or an array of blog posts. Or if a modal is open or not and which tab within it is active.
* React components with state render UI based on that state. When the state of components changes, so does the component UI.
* That makes understanding when and how to change the state of your component important. At the end of this tutorial, you should know how setState works, and be able to avoid common pitfalls that many of us hit when learning React.
* setState() is the only legitimate way to update state after the initial state setup.

# Handling Events
Handling events with React elements is very similar to handling events on DOM elements. There are some syntactic differences:
1. React events are named using camelCase, rather than lowercase.
2. With JSX you pass a function as the event handler, rather than a string.
3. you cannot return false to prevent default behavior in React. You must call preventDefault explicitly.
4. When you define a component using an ES6 class, a common pattern is for an event handler to be a method on the class


### Important Links : 
https://css-tricks.com/understanding-react-setstate/
https://reactjs.org/docs/handling-events.html
https://reactjs.org/docs/forms.html
https://reactjs.org/docs/state-and-lifecycle.html
https://reactjs.org/docs/components-and-props.html


