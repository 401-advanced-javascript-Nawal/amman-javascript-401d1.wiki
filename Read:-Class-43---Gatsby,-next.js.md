# Gatsby, next.js
### Lately Gatsby and Next have gotten lots of attention. At first glance, they both seem very similar.
### They both:

* _Generate very performant websites._
* _Creates SPA out-of-the-box._
* _Creates good SEO out-of-the-box_
* _Have an awesome developer experience._


## Static site generator vs. server-side rendered pages.

* A static site generator generates static HTML on build time. It doesn’t use a server.
* With server-side rendering, it dynamically generates the HTML every time a new request comes in. It uses a server for this.
* Gatsby is a static site generator tool.
* Next is mainly a tool for server-side rendered pages (although it also supports static exports)


## Gatsby handles your data
* Another big difference between the two toolkits is how they handle data.
* Gatsby dictates how you should handle data in your app.
* Next does not dictate how you should handle your data. How you do it is entirely up to you.
* So how does Gatsby handle data? All data for your whole apps go into GraphQL. Let’s say you fetch data from an API. Then you first have to tell Gatsby to import the data into a GraphQL database.
* Your React components fetches the data from the GraphQL endpoint.
* Gatsby also has lots of plugins for various data sources which (in theory) makes it easy to integrate against many data sources. Some examples of data sources plugins are contentful, Wordpress, MongoDB and GraphQL
* When building for production, GraphQL is no longer used, but the data is persisted into JSON files instead.
* With Next on the other hand, how you manage your data is up to you. You have to decide on your own architecture how to manage data. You have to make a decision if you want to use GraphQL, Redux, pure React.

----------------------------------------------------------------------------------------------
# Important Links 

https://geekflare.com/best-javascript-frameworks/

https://stackify.com/php-frameworks-development/

https://nextjs.org/learn/basics/getting-started

https://www.gatsbyjs.org/tutorial/

https://nextjs.org/docs

https://www.gatsbyjs.org/docs/

https://angularjs.org/

https://angular.io/

https://vuejs.org/

https://backbonejs.org/

https://emberjs.com/

https://knockoutjs.com/

https://laravel.com/
