# Redux - Asynchronous Actions
* actions in Redux are dispatched synchronously.
* Redux allows for middleware that sits between an action being dispatched and the action reaching the reducers.
* There are two very popular middleware libraries that allow for side effects and asynchronous actions: **Redux Thunk** and **Redux Saga**.
* **Redux Thunk** is a middleware that lets you call action creators that return a function instead of an action object.
* That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.
* **a thunk** is a concept in programming where a function is used to delay the evaluation/calculation of an operation.

## Basic Usage
1. The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data.
2. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.
----------------------------------------------------------------------------------------------------------
- **Redux Thunk middleware** _allows you to write action creators that return a function instead of an action. The thunk can be used to delay the dispatch of an action, or to dispatch only if a certain condition is met. The inner function receives the store methods dispatch and getState as parameters._

```javascript 
const INCREMENT_COUNTER = 'INCREMENT_COUNTER';

function increment() {
  return {
    type: INCREMENT_COUNTER,
  };
}

function incrementAsync() {
  return (dispatch) => {
    setTimeout(() => {
      // Yay! Can invoke sync or async actions with `dispatch`
      dispatch(increment());
    }, 1000);
  };
}
```

```javascript 
function incrementIfOdd() {
  return (dispatch, getState) => {
    const { counter } = getState();

    if (counter % 2 === 0) {
      return;
    }

    dispatch(increment());
  };
}
```

- A **thunk** _is a function that wraps an expression to delay its evaluation._
```javascript
// calculation of 1 + 2 is immediate
// x === 3
let x = 1 + 2;

// calculation of 1 + 2 is delayed
// foo can be called later to perform the calculation
// foo is a thunk!
let foo = () => 1 + 2;
```

`Any return value from the inner function will be available as the return value of dispatch itself. This is convenient for orchestrating an asynchronous control flow with thunk action creators dispatching each other and returning Promises to wait for each other’s completion.`
----------------------------------------------------------------------------------------------------------
# React Suspense
* _**Suspense** is a new React feature that was announced recently at the JSConf Conference in Iceland. It aims to help with handling async operations respectively in regard to CPU power and data fetching._
* _Suspense allows you to defer rendering part of your application tree until some condition is met._
* _All you have to do is check if the data has been successfully fetched, and if not, show a spinner._
----------------------------------------------------------------------------------------------------------
* Important Links : 
https://github.com/reduxjs/redux-thunk

https://alligator.io/redux/redux-thunk/

https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/

----------------------------------------------------------------------------------------------------------

For more details on why thunks are useful, see:

Stack Overflow: Dispatching Redux Actions with a Timeout
http://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559
Dan Abramov explains the basics of managing async behavior in Redux, walking through a progressive series of approaches (inline async calls, async action creators, thunk middleware).

Stack Overflow: Why do we need middleware for async flow in Redux?
http://stackoverflow.com/questions/34570758/why-do-we-need-middleware-for-async-flow-in-redux/34599594#34599594
Dan Abramov gives reasons for using thunks and async middleware, and some useful patterns for using thunks.

What the heck is a "thunk"?
https://daveceddia.com/what-is-a-thunk/
A quick explanation for what the word "thunk" means in general, and for Redux specifically.

Thunks in Redux: The Basics
https://medium.com/fullstack-academy/thunks-in-redux-the-basics-85e538a3fe60
A detailed look at what thunks are, what they solve, and how to use them.