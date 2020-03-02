# Context API
### Context provides a way to pass data through the component tree without having to pass props down manually at every level.

## When to Use Context 
_Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language_

## Before You Use Context
* Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparingly because it makes component reuse more difficult.
* If you only want to avoid passing some props through many levels, component composition is often a simpler solution than context.

## API
1. **React.createContext** :
* Creates a Context object. When React renders a component that subscribes to this Context object it will read the current context value from the closest matching Provider above it in the tree.
* The defaultValue argument is only used when a component does not have a matching Provider above it in the tree.

```javascript 
const MyContext = React.createContext(defaultValue);
```

2. **Context.Provider** : 
* Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes.
* Accepts a value prop to be passed to consuming components that are descendants of this Provider. One Provider can be connected to many consumers. Providers can be nested to override values deeper within the tree.

```javascript 
<MyContext.Provider value={/* some value */}>
```

3. **Class.contextType** : 
_The contextType property on a class can be assigned a Context object created by React.createContext(). This lets you consume the nearest current value of that Context type using this.context. You can reference this in any of the lifecycle methods including the render function._

```javascript 
class MyClass extends React.Component {
  componentDidMount() {
    let value = this.context;
    /* perform a side-effect at mount using the value of MyContext */
  }
  componentDidUpdate() {
    let value = this.context;
    /* ... */
  }
  componentWillUnmount() {
    let value = this.context;
    /* ... */
  }
  render() {
    let value = this.context;
    /* render something based on the value of MyContext */
  }
}
MyClass.contextType = MyContext;
```


4. **Context.Consumer** :
* A React component that subscribes to context changes. This lets you subscribe to a context within a function component.
* Requires a function as a child. The function receives the current context value and returns a React node. The value argument passed to the function will be equal to the value prop of the closest Provider for this context above in the tree. If there is no Provider for this context above, the value argument will be equal to the defaultValue that was passed to createContext().

```javascript 
<MyContext.Consumer>
  {value => /* render something based on the context value */}
</MyContext.Consumer>
```

5. **Context.displayName** :
_Context object accepts a displayName string property. React DevTools uses this string to determine what to display for the context._

```javascript 
const MyContext = React.createContext(/* some value */);
MyContext.displayName = 'MyDisplayName';

<MyContext.Provider> // "MyDisplayName.Provider" in DevTools
<MyContext.Consumer> // "MyDisplayName.Consumer" in DevTools
```


## Caveats
_Because context uses reference identity to determine when to re-render, there are some gotchas that could trigger unintentional renders in consumers when a provider’s parent re-renders._


----------------------------------------------------------------------------------------------------

Important Links : 
https://reactjs.org/docs/context.html
https://medium.com/swlh/snackbars-in-react-an-exercise-in-hooks-and-context-299b43fd2a2b
https://github.com/diegohaz/awesome-react-context





