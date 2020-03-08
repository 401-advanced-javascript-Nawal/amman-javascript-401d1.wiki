# Redux - Combined Reducers
* The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore.

* The resulting reducer calls every child reducer, and gathers their results into a single state object. The state produced by combineReducers() namespaces the states of each reducer under their keys as passed to combineReducers()

* You can control state key names by using different keys for the reducers in the passed object

* A popular convention is to name reducers after the state slices they manage, so you can use ES6 property shorthand notation: combineReducers({ counter, todos }). 

```javascript 
rootReducer = combineReducers({potato: potatoReducer, tomato: tomatoReducer})
// This would produce the following state object
{
  potato: {
    // ... potatoes, and other state managed by the potatoReducer ...
  },
  tomato: {
    // ... tomatoes, and other state managed by the tomatoReducer, maybe some nice sauce? ...
  }
}
```

## Arguments
* **reducers**(Object): An object whose values correspond to different reducing functions that need to be combined into one. See the notes below for some rules every passed reducer must follow.

## Returns
* (**Function**): A reducer that invokes every reducer inside the reducers object, and constructs a state object with the same shape.

### Any reducer passed to combineReducers must satisfy these rules:
1. For any action that is not recognized, it must return the state given to it as the first argument.

2. It must never return undefined. It is too easy to do this by mistake via an early return statement, so combineReducers throws if you do that instead of letting the error manifest itself somewhere else.

3. If the state given to it is undefined, it must return the initial state for this specific reducer. According to the previous rule, the initial state must not be undefined either. It is handy to specify it with ES6 optional arguments syntax, but you can also explicitly check the first argument for being undefined.
-------------------------------------------------------------------------------------------------------
> Example

`reducers/todos.js`
```javascript 
export default function todos(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([action.text])
    default:
      return state
  }
}
```

`reducers/counter.js`
```javascript 
export default function counter(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1
    case 'DECREMENT':
      return state - 1
    default:
      return state
  }
}
```

`reducers/index.js`
```javascript
import { combineReducers } from 'redux'
import todos from './todos'
import counter from './counter'

export default combineReducers({
  todos,
  counter
})
```

`App.js`
```javascript
import { createStore } from 'redux'
import reducer from './reducers/index'

const store = createStore(reducer)
console.log(store.getState())
// {
//   counter: 0,
//   todos: []
// }

store.dispatch({
  type: 'ADD_TODO',
  text: 'Use Redux'
})
console.log(store.getState())
// {
//   counter: 0,
//   todos: [ 'Use Redux' ]
// }
```
-------------------------------------------------------------------------------------------------------
# Using combineReducers
* The most common state shape for a Redux app is a plain Javascript object containing "slices" of domain-specific data at each top-level key.
* the most common approach to writing reducer logic for that state shape is to have "slice reducer" functions, each with the same (state, action) signature, and each responsible for managing all updates to that specific slice of state.
* Multiple slice reducers can respond to the same action, independently update their own slice as needed, and the updated slices are combined into the new state object.

_Redux provides the combineReducers utility to implement that behavior. It is an example of a higher-order reducer, which takes an object full of slice reducer functions, and returns a new reducer function._


### There are several important ideas to be aware of when using combineReducers:
* First and foremost, combineReducers is simply a utility function to simplify the most common use case when writing Redux reducers. You are not required to use it in your own application, and it does not handle every possible scenario.
* While Redux itself is not opinionated about how your state is organized, combineReducers enforces several rules to help users avoid common errors.
* One frequently asked question is whether Redux "calls all reducers" when dispatching an action. Since there really is only one root reducer function, the default answer is "no, it does not"
* You can use it at all levels of your reducer structure, not just to create the root reducer.

### Defining State Shape
_There are two ways to define the initial shape and contents of your store's state:_
1. create store function can take preloaded State as its second argument. 
2. The other way is for the root reducer to return the initial state value when the state argument is undefined

> Example
```javascript 
// reducers.js
export default theDefaultReducer = (state = 0, action) => state

export const firstNamedReducer = (state = 1, action) => state

export const secondNamedReducer = (state = 2, action) => state

// rootReducer.js
import { combineReducers, createStore } from 'redux'

import theDefaultReducer, {
  firstNamedReducer,
  secondNamedReducer
} from './reducers'

// Use ES6 object literal shorthand syntax to define the object shape
const rootReducer = combineReducers({
  theDefaultReducer,
  firstNamedReducer,
  secondNamedReducer
})

const store = createStore(rootReducer)
console.log(store.getState())
// {theDefaultReducer : 0, firstNamedReducer : 1, secondNamedReducer : 2}
```

-------------------------------------------------------------------------------------------------------
* Important Links : 

https://redux.js.org/recipes/structuring-reducers/using-combinereducers/

https://redux.js.org/api/combinereducers/