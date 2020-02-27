# Hooks
### Hook: A hook is a special function that lets you “hook into” React features. 
### React hooks allow to easily create and manage state in a functional component.
### Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.


- Hooks are JavaScript functions, but they impose additional rules:
1. Hooks must be named with a use prefix (i.e. useFishingPole)
2. Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
3. Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions. (There is just one other valid place to call Hooks — your own custom Hooks. We’ll learn about them in a moment.)

### Built In Hooks
**useState()**
Returns a stateVariable and setterFunction for you to use to manage state in a functional component

### When would I use a Hook?
If you write a function component and realize you need to add some state to it, previously you had to convert it to a class. Now you can use a Hook inside the existing function component. We’re going to do that right now!
Hooks don’t work inside classes. But you can use them instead of writing classes.
In a function component, we have no this, so we can’t assign or read this.state. Instead, we call the useState Hook directly inside our component

### Hooks are : 
**Completely opt-in**:You can try Hooks in a few components without rewriting any existing code. But you don’t have to learn or use Hooks right now if you don’t want to.

**100% backwards-compatible**: Hooks don’t contain any breaking changes.

**Available now**: Hooks are now available with the release of v16.8.0.

**There are no plans to remove classes from React**

**Hooks don’t replace your knowledge of React concepts**

--------------------------------------------------------------------------------------------------------------
# Motivation
_Hooks solve a wide variety of seemingly unconnected problems in React that we’ve encountered over five years of writing and maintaining tens of thousands of components. Whether you’re learning React, use it daily, or even prefer a different library with a similar component model, you might recognize some of these problems._

## It’s hard to reuse stateful logic between components
* React doesn’t offer a way to “attach” reusable behavior to a component.
* If you’ve worked with React for a while, you may be familiar with patterns like render props and higher-order components that try to solve this.
* But these patterns require you to restructure your components when you use them, which can be cumbersome and make code harder to follow.
* If you look at a typical React application in React DevTools, you will likely find a “wrapper hell” of components surrounded by layers of providers, consumers, higher-order components, render props, and other abstractions.
* While we could filter them out in DevTools, this points to a deeper underlying problem: React needs a better primitive for sharing stateful logic.
* With Hooks, you can extract stateful logic from a component so it can be tested independently and reused.

* _Hooks allow you to reuse stateful logic without changing your component hierarchy_.

## Complex components become hard to understand
* We’ve often had to maintain components that started out simple but grew into an unmanageable mess of stateful logic and side effects.
* Each lifecycle method often contains a mix of unrelated logic.
* However, the same componentDidMount method might also contain some unrelated logic that sets up event listeners, with cleanup performed in componentWillUnmount. 
* Mutually related code that changes together gets split apart, but completely unrelated code ends up combined in a single method. This makes it too easy to introduce bugs and inconsistencies.
* In many cases it’s not possible to break these components into smaller ones because the stateful logic is all over the place. It’s also difficult to test them. This is one of the reasons many people prefer to combine React with a separate state management library.

_* Hooks let you split one component into smaller functions based on what pieces are related (such as setting up a subscription or fetching data._

## Classes confuse both people and machines
* In addition to making code reuse and code organization more difficult, we’ve found that classes can be a large barrier to learning React.
* People can understand props, state, and top-down data flow perfectly well but still struggle with classes.
* The distinction between function and class components in React and when to use each one leads to disagreements even between experienced React developers.
* React has been out for about five years, and we want to make sure it stays relevant in the next five years.
* class components can encourage unintentional patterns that make these optimizations fall back to a slower path. Classes present issues for today’s tools.

_* Hooks let you use more of React’s features without classes._






--------------------------------------------------------------------------------------------------------------

Important Links : 
Using the Effect Hook ==> https://reactjs.org/docs/hooks-effect.html

Using the State Hook ==> https://reactjs.org/docs/hooks-state.html

Hooks API Reference ==> https://reactjs.org/docs/hooks-reference.html

Hooks at a Glance ==> https://reactjs.org/docs/hooks-overview.html




