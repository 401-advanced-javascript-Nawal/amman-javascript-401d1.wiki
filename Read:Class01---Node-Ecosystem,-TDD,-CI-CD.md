# Use Your Computer Like A Developer
## For saving your time, follow the below : 
1. Keep all of your projects in one place and always use version control. 
2. Use git best practices, even when you are working on personal projects! 
3. Use the command line whenever possible.


# File Naming Rules
1. Use lowercase for all code file names.
2. Use kabob-case (“-“ separated words) for all code filenames with multiple “words”.
3. If you are forcing a file to be first or last in a listing or are calling out the importance, it is standard to capitalize on the entire filename.


# Node.js
1. Node.js is an open-source framework for writing Javascript on your operating system.
2. It is compromised of the V8 Javascript runtime and the NodeAPIs.
3. V8 supports many features in the latest version of Javascript, called ES6 (or ES2015).
4. V8 is the Javascript runtime developed for the Chrome browser and is written in C and C++. 
5. The Node APIs are written in C, C++, and Javascript.
6. Node was developed to enable developers to easily write code with asynchronous input and output (I/O).
7. Node.js uses an event loop that is driven and non-blocking architecture - this enables Node.js to have very low overhead when it is not running.


# package.json
1. The package.json file is used to describe and configure a Node.js package.

2. The only two fields that are required by a package.json are name and version.

3.we often use npm init or npm init -y to automate the creation of this file.

4. If a package has external dependencies, they are listed by name and version under the field dependencies and devDependencies. 

5. If the package depends on an external package to run, the external package should be listed under dependencies. If the external package is only needed in development (like a testing framework), it should be listed under devDependencies.

6.package.json files can have a scripts field where keys can be associated with UNIX commands. This gives us the ability to create custom automation scripts


# Semantic Versioning
1. The Node.js/NPM community follows semantic versioning (“_**semver**_”). Semantic versioning describes how to manage version changes to a software product.
2._**Semver **_formats the version number using a MAJOR.MINOR.PATCH construct.
3. You should change a MAJOR version when you make incompatible API changes.
4.a MINOR version when you add functionality in a backward-compatible manner.
5. a PATCH version when you make backward-compatible bug fixes.


# CommonJS modules
1. Node.js supports CommonJS modules. These modules enable developers with the ability to organize their code into small files that define specific functionality.
2. This plays a huge role in allowing Javascript developers to build large and scalable applications.
3. In a CommonJS module, anything that is assigned to module.exports can be accessible to another module through invoking the require function.
4. The require function expects a relative or absolute path to the module being imported, like require('./relative/path/to/the/module.js').
5. CommonJS modules can not be co-dependent.


# Test-Driven Development
### Test-driven development (TDD) is a methodology for writing code. 

## TDD Advantages : 
1.let  the developers to create small and testable features.
2.TDD can speed up development time.
3. validate the integrity of the new code.
4.help developers understand their goals. 

## TDD Steps : 
1. **RED**: Make a plan for the code, Write tests that will run your code and check for expected behaviors, if you run your tests, they should fail (red).
2. **GREEN**: Write code to pass the specifications of your tests, without making it perfect. If you succeed, when you run your tests, they should pass (green).
3. **Refactor**: Refactor your code for speed, memory optimization, and most importantly readability. Your tests should still pass after this step.


# Running Tests
1.Install jest and eslint as dependencies
2.Install a valid .eslintrc.json file in your project
3. Edit your package.json to include test commands.
4.Run npm test in your project to run your test suite
5. Run npm run test-watch in your project to continually test your code as you develop.


# Continuous Integration(CI)
1. Continuous Integration (CI) is the process of regularly merging individually developed features of code into a shared repository as frequently as they are made. 
2. You could simply use git to merge code into a master branch.

### But CI have a lot of patterns can be developed like : 
1.automate static analysis (lining).
2.running unit and integration tests.
3. testing platform support.
4. enforcing code reviews.


# Continuous Delivery(CD) 
### Continuous Delivery (CD) is the process of deploying software in short cycles by ensuring that software can be deployed at any time, CD pairs very will with advanced CI setups.


# Github Actions
1. Github Actions is a hosted and distributed continuous integration service (CI) that is most often used to build and test software projects hosted on GitHub.
2. Actions are configured by adding a rules file (.yml formatted) in a folder named .github/workspaces in the root directory of the repository.
3. This file specifies the programming language used, the desired building and testing environment and various other parameters.
4. Once you have the setup completed, Github will automatically run your tests on every push and/or pull request.
5. It can (and will) prevent you from merging to a branch (such as master) and hence do a deployment to a production server when your tests are not passing.



