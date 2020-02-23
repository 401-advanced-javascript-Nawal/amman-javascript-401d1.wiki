# React Testing
**Snapshots** : Make assertions on the exact rendered markup (with content) at any state of the application.

**Render Testing** :Similar to snapshots, but allows for jQuery-like inspection of the virtual DOM tree

**Shallow Testing** :Executes and renders the called/container component, but does not compose children.

**Mounting** :Executes the full component and children. Allows for inspection of rendered Virtual DOM as well as the current state

_Using a combination of approaches, you can easily “use” your application and ensure that things are changing both visually and physically (elements and state) as you expect._

# Deployment
* _React in development mode uses a node service to create a live website that refreshes as you write code. This is NOT what actually gets deployed when you want your React website to go live. React, remember is an index.html file that uses Javascript to render components in the browser. The node server is only there to aid in your development._

> **npm run build**

* _This command, executed from the root folder of your React application will output a “static website” containing no more than the index.html, .js and .css files required to open your app. Nearly the same files as you would have deployed in Code 201, but with much better code!_

### Deploying to GitHub Pages
_1. Enable GitHub Pages on your domain, using the gh-pages branch_

_2. Create a Personal Access Token in your GitHub account_

_3. Add this token as a “Secret” called PERSONAL_TOKEN in the repository housing your react app_

_4. Add the react workflow .yml file to your repository (in .github/workflows)_

* _This will initiate a GitHub Action whenever you push (or merge) code into your repository. This action will run the build command for you, create a new branch called gh-pages and deploy your React static files to that branch, which you can then view at the Github Pages link provided to you_

### Deploying to AWS (s3)
**Create a new Bucket**: Storage containers for static assets, Essentially, these are “folders”.

**Objects**: These are the things in the buckets (your files), Upload the contents of your React application build folder to your bucket.

**Set up to serve websites**: Properties Tab “Static Web Hosting” option.

### Deploying to AWS Amplify
* Create a new Amplify Workflow
* Point the workflow at your GitHub repository (master branch)
* Merge your code to master on GitHub
* That’s it … Amplify will monitor your repository for changes, pull, build, and deploy your React app automatically
* Eventually, there’s a usage charge for the service, depending on your traffic level

### Deploying to Netlify
* Create a netlify.com account
* Create a new application
* Point the application at your GitHub repository (master branch)
* Merge your code to master on GitHub
* That’s it … Netlify will monitor your repository for changes, pull, build, and deploy your React app automatically

### Deploying to an “old school” host, such as godaddy.com
* Create your account
* Open an FTP connection to your hosting company with a tool like Transmit or FileZilla
* Navigate to the web root folder
* Upload the contents of your react application’s build folder

*Important Links : 
_Running Tests_ ==> https://create-react-app.dev/docs/running-tests/

_Snapshot Testing _==> https://jestjs.io/docs/en/snapshot-testing

_Shallow Rendering API_ ==> https://airbnb.io/enzyme/docs/api/shallow.html

_Static Rendering API_ ==> https://airbnb.io/enzyme/docs/api/render.html

_Full Rendering API (mount(...))_ ==> https://airbnb.io/enzyme/docs/api/mount.html






















