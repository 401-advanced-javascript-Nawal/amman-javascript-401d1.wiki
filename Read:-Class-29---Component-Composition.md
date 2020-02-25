# Routing
1. Using react-router, you can easily toggle the visibility of components (or even pages) based on the URL/Route that the user engages with.

**import { Route } from 'react-router-dom';**

2. To use Browser Router properly, you eliminate your use of <a> tags and instead use it’s built-in <Link> component.

**<Link to="/">Home</Link>**
**<Link to="/stuff">Stuff</Link>**

3. In practice, then, use the router component to look at either / or /stuff and based on that, displaying either the Home or the List component…

 **<Route exact path="/" component={Home} />**
 **<Route exact path="/stuff" render={() => <List>{items}</List>} />**

# Component Composition - Logical
**In this setup, you are sending your child components the raw data and allowing them to render the output as they decide.**

**// Dashboard Wrapper**
**//  - feeds the SearchForm some methods**
**//  - then feeds the results some data**

**<Dashboard>**
  **<SearchForm handler={this.doTheSearch} />**
  **<Results data={this.state.results} />**
**</Dashboard>**

**// .. Results Component**
**<ul>**
  **{this.props.data.map( (item,i) => <li key={i}>{item}</li> );**
**</ul>**

# Component Composition - Using Logic-less Children
This is typically used when your children are already in JSX form (pre-rendered) and you need to display them as a whole. A good example might be a gallery of images

**<Dashboard>**
  **render() {**
    **let listings = {this.state.results.map( (item,i) => <li key={i}>{item}</li> );**
  **}**
  **<SearchForm handler={this.doTheSearch} />**
  **<Results>**
    **{ listings.map( listing => listing ) }**
  **</Results>**
**</Dashboard>**

**// Results Component**

**<ul>**
  **{this.props.children}**
**</ul>**

--------------------------------------------------------------------------------------------------
# The Router
* When starting a new project, you need to determine which type of router to use. For browser based projects, there are <BrowserRouter> and <HashRouter> components.
* The <BrowserRouter> should be used when you have a server that will handle dynamic requests (knows how to respond to any possible URI)
* <HashRouter> should be used for static websites (where the server can only respond to requests for files that it knows about).
* Usually it is preferable to use a <BrowserRouter>, but if your website will be hosted on a server that only serves static files, then the <HashRouter> is a good solution.

# Routes
_The <Route> component is the main building block of React Router. Anywhere that you want to only render content based on the location’s pathname, you should use a <Route> element._

# Path
_A <Route> expects a path prop, which is a string that describes the pathname that the route matches — for example, <Route path='/roster'/> should match a pathname that begins with /roster 2. When the current location’s pathname is matched by the path, the route will render a React element. When the path does not match, the route will not render anything 3._


# Containment
_Some components don’t know their children ahead of time. This is especially common for components like Sidebar or Dialog that represent generic “boxes”._

# Specialization
_Sometimes we think about components as being “special cases” of other components. For example, we might say that a WelcomeDialog is a special case of Dialog._

--------------------------------------------------------------------------------------------------

### Important Links 
https://www.freecodecamp.org/news/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030/
https://codeburst.io/a-quick-intro-to-reacts-props-children-cb3d2fce4891
https://blog.pshrmn.com/simple-react-router-v4-tutorial/
https://reactjs.org/docs/composition-vs-inheritance.html
https://reacttraining.com/react-router/web/api






