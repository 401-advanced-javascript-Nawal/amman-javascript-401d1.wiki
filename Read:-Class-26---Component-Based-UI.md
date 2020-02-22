# Component-Based UI: React, Angular, Vue.

### React: A JavaScript library for building user interfaces

## Declarative: 
* React makes it painless to create interactive UIs. Design simple views for each state in your application, and React will efficiently update and render just the right components when your data changes.
* Declarative views make your code more predictable and easier to debug.

## Component-Based
* Build encapsulated components that manage their own state, then compose them to make complex UIs.
* Since component logic is written in JavaScript instead of templates, you can easily pass rich data through your app and keep the state out of the DOM.

## A Simple Component
* React components implement a render() method that takes input data and returns what to display. 
* JSX is optional and not required to use React. 

## A Stateful Component
* In addition to taking input data (accessed via this.props), a component can maintain internal state data (accessed via this.state). When a component’s state data changes, the rendered markup will be updated by re-invoking render().

## An Application
* Using props and state, we can put together a small Todo application. 

## A Component Using External Plugins
* React allows you to interface with other libraries and frameworks.


# Introducing JSX
**It is called JSX, and it is a syntax extension to JavaScript. We recommend using it with React to describe what the UI should look like. JSX may remind you of a template language, but it comes with the full power of JavaScript.**

### Why JSX?
* React embraces the fact that rendering logic is inherently coupled with other UI logic: how events are handled, how the state changes over time, and how the data is prepared for display.
* Instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both.
* React doesn’t require using JSX, but most people find it helpful as a visual aid when working with UI inside the JavaScript code. It also allows React to show more useful error and warning messages.

_**For more examples ==>**_ https://reactjs.org/docs/introducing-jsx.html

# Rendering Elements
* Unlike browser DOM elements, React elements are plain objects, and are cheap to create. React DOM takes care of updating the DOM to match the React elements.
* To render a React element into a root DOM node, pass both to ReactDOM.render():
* It calls ReactDOM.render() every second from a setInterval() callback.
* React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.

_**For more examples**_ ==> : https://reactjs.org/docs/rendering-elements.html


# Important Links: 
Sass Blog CSS with superpowers ==> https://sass-lang.com/

Try It Out  == > https://www.sassmeister.com/

Sass cheatsheet ==> https://devhints.io/sass

React.js cheatsheet ==> https://devhints.io/react
