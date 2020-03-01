# Custom Hooks
_Hooks are just functions! Anything that is a function can become a Hook._

_Custom Hooks are JavaScript functions whose names are prefixed with the word use._

_A custom Hook is a normal function but we hold them to a different standard. By adding the word use to the beginning, it lets us know that this function follows the rules of Hooks._

_Custom Hooks are a convention that naturally follows from the design of Hooks, rather than a React feature._
_Pass Information Between Hooks_

_Traditionally in React, we’ve had two popular ways to share stateful logic between components: render props and higher-order components._

_When we want to share logic between two JavaScript functions, we extract it to a third function_

_Its name should always start with use so that you can tell at a glance that the rules of Hooks apply to it._

_Custom Hooks are a mechanism to reuse stateful logic (such as setting up a subscription and remembering the current value), but every time you use a custom Hook, all state and effects inside of it are fully isolated._

_Each call to a Hook gets the isolated state._

----------------------------------------------------------------------------------------------------------------

# UseHooks()

1. **useAsync** : 
It's generally a good practice to indicate to users the status of any async request,Rather then litter your components with a bunch of useState calls to keep track of the state of an async function, you can use our custom hook which takes an async function as an input and returns the pending, value, and error values we need to properly update our UI.

2. **useRequireAuth** : A common need is a way to redirect the user if they are signed out and trying to view a page that should require them to be authenticate,Using the power of hook composition we can keep the other two hooks as simple as possible and just utilize our new useRequireAuth when redirection is needed.

3. **useRouter**: If you use React Router you might have noticed they recently added a number of useful hooks, specifically useParams, useLocation, useHistory, and use useRouteMatc,In this recipe we show how easy it is to compose multiple hooks and combine their returned state into a single object,It makes a lot of sense for libraries like React Router to offer a selection of low-level hooks, as using only the hook you need can minimize unnecessary re-renders.

4. **useAuth**: A very common scenario is you have a bunch of components that need to render different depending on whether the current user is logged in and sometimes call authentication methods like signin, signout, sendPasswordResetEmail, et, This is a perfect use-case for a useAuth hook that enables any component to get the current auth state and re-render if it changes.

5. **useEventListener**: If you find yourself adding a lot of event listeners using useEffect you might consider moving that logic to a custom hook.

6. **useWhyDidYouUpdate** : This hook makes it easy to see which prop changes are causing a component to re-render. If a function is particularly expensive to run and you know it renders the same results given the same props you can use the React.memo higher order component.

7. **useDarkMode**: This hook handles all the stateful logic required to add a ☾ dark mode toggle to your website. It utilizes localStorage to remember the user's chosen mode, defaults to their browser or OS level setting using the prefers-color-scheme media query and manages the setting of a .dark-mode className on body to apply your styles.

8. **useMedia**: This hook makes it super easy to utilize media queries in your component logic.

9. **useLockBodyScroll** : Sometimes you want to prevent your users from being able to scroll the body of your page while a particular component is absolutely positioned over your page (think modal or full-screen mobile menu).

10. **useTheme** : This hook makes it easy to dynamically change the appearance of your app using CSS variables. You simply pass in an object containing key/value pairs of the CSS variables you'd like to update and the hook updates each variable in the document's root element. This is useful in situations where you can't define styles inline (no pseudo class support) and there are too many style permutations to include each theme in your stylesheet (such as a web app that lets users customize the look of their profile).

----------------------------------------------------------------------------------------------------------------
# 10 React Hooks you Should Have in Your Toolbox
1. useArray hook
2. react-use-form-state hook
3. react-fetch-hook
4. useMedia hook
5. react-useportal hook
6. react-firebase-hooks
7. use-onClickOutside hook
8. useIntersectionObserver hook
9. use-location hook
10. use-redux hook

----------------------------------------------------------------------------------------------------------------

* Important Links : 

https://www.telerik.com/kendo-react-ui/react-hooks-guide/#toc-custom-react-hooks

https://usehooks.com/

https://reactjs.org/docs/hooks-custom.html

https://github.com/rehooks/awesome-react-hooks

https://blog.bitsrc.io/10-react-custom-hooks-you-should-have-in-your-toolbox-aa27d3f5564d

