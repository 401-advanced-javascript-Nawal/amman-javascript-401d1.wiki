# Redux
**A Predictable State Container for JS Apps**
**React Redux is the official React binding for Redux. It lets your React components read data from a Redux store, and dispatch actions to the store to update data.**

### Predictable
**Redux helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test.**

### Centralized
**Centralizing your application's state and logic enables powerful capabilities like undo/redo, state persistence, and much more.**

### Debuggable
**The Redux DevTools make it easy to trace when, where, why, and how your application's state changed. Redux's architecture lets you log changes, use "time-travel debugging", and even send complete error reports to a server.**

### Flexible
**Redux works with any UI layer, and has a large ecosystem of addons to fit your needs.**

### Quick Start 
`* Installation`
```javascript 
npm install react-redux
```

`* Provider`
_React Redux provides <Provider />, which makes the Redux store available to the rest of your app:_
```javascript 

import React from 'react'
import ReactDOM from 'react-dom'

import { Provider } from 'react-redux'
import store from './store'

import App from './App'

const rootElement = document.getElementById('root')
ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  rootElement
)
```

`* connect()`
_React-Redux provides a connect function for you to connect your component to the store._

```javascript 
import { connect } from 'react-redux'
import { increment, decrement, reset } from './actionCreators'

// const Counter = ...

const mapStateToProps = (state /*, ownProps*/) => {
  return {
    counter: state.counter
  }
}

const mapDispatchToProps = { increment, decrement, reset }

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(Counter)
```

------------------------------------------------------------------------------------------------------------------
# Why Use React Redux?
**Redux itself is a standalone library that can be used with any UI layer or framework, including React, Angular, Vue, Ember, and vanilla JS. Although Redux and React are commonly used together, they are independent of each other.**

**If you are using Redux with any kind of UI framework, you will normally use a "UI binding" library to tie Redux together with your UI framework, rather than directly interacting with the store from your UI code.**

------------------------------------------------------------------------------------------------------------------
# Reasons to Use React Redux

1. It is the Official Redux UI Bindings for React
2. It Encourages Good React Architecture
3. It Implements Performance Optimizations For You
4. Community Support

------------------------------------------------------------------------------------------------------------------
### Important Links : 

https://www.freecodecamp.org/news/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6/

https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9

https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1

https://www.npmjs.com/package/enzyme-redux

https://github.com/codefellows/seattle-javascript-401n4/blob/master/lectures/36-asynchronous-actions/demos/todo/client/src/app/middleware/__test__/reporter.test.js

* Example ==> https://www.npmjs.com/package/enzyme-redux
* Documentation ==> https://react-redux.js.org/using-react-redux/connect-mapstate





