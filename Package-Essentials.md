_This is an evergrowing list of packages used in our React environments. This list may change periodically as our knowledge of the React world and our understanding of our React environment grows with time. That being said, the intent of this list is to showcase the essential packages that will allow to setup a full feature React environment. Some exceptional packages that are specific to the given project or environment may be omitted as they would not necessarily be used in all environments._

_The following packages can be installed on your React environment by running the `npm install` command. See [here](http://andrewhfarmer.com/build-your-own-starter) for a quick how-to on setting up your React environment._

## React

> React is a JavaScript library for building user interfaces.

* **react**: ([Documentation](https://facebook.github.io/react/docs/getting-started.html))
* **react-dom**: ([Getting Started](https://www.npmjs.com/package/react-dom)) Faciliates rendering of components on client-side and server-side
* **react-router**: ([Documentation](https://github.com/reactjs/react-router/tree/master/docs)) URL-based component rendering.
* **react-tap-event-plugin**: ([Repo](react-tap-event-plugin)) Fixes [300ms tap delay bug](https://developers.google.com/web/updates/2013/12/300ms-tap-delay-gone-away) on React components.
* **react-redirect**: ([Readme](https://github.com/Driftt/react-redirect)) Declarative implementation of redirection within your React application.

**Notes**
* _react-tap-event-plugin_ will become deprecated in a future release of React (1.0)

## Redux

> Redux helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test.

* **redux**: ([Documentation](http://redux.js.org/)) A predictable state container for managing your client-side data.
* **react-redux**: ([Readme](http://redux.js.org/docs/basics/UsageWithReact.html)) React binding for redux.
* **react-router-redux**: ([Readme](https://github.com/reactjs/react-router-redux)) React bindings for syncing React Router to Redux
* **immutable**: ([Documentation](https://facebook.github.io/immutable-js/)) Enforces immutable data structures to the redux store.
* **redux-thunk**: ([Readme](https://github.com/gaearon/redux-thunk)) Allows to write action creators that can perform asynchronous dispatches to the store.

**Notes**
* _redux-thunk_: "If you're not sure whether you need it, [you probably don't](http://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559)" 
* [_redux-act_](https://github.com/pauldijou/redux-act): Might be an interesting package to use in order to reduce the amount of code around setting up action creators and reducers - in the goal of keeping the code [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

## Jest

> Jest is a JavaScript unit testing framework, used by Facebook to test services and React applications.

* **jest**: ([Documentation](https://facebook.github.io/jest/)) Javascript test framework for React.
* **jest-cli**: Command-line extension to Jest framework.
* **enzyme**: ([Documentation](http://airbnb.io/enzyme/index.html)) Testing library for Jest, facilitating asserts, manipulations and traversals. Also enable simpler action simulations on elements.
* **sinon**: ([Documentation](http://sinonjs.org/)) Standalone function mocking and spies for testing purposes.

## Material UI

* **material-ui**: ([Documentation](http://www.material-ui.com/#/)) React component library implementing Google's Material Design.

## Webpack

> Webpack is a module bundler which takes modules with dependencies and generates static assets by bundling them together based on some configuration.

* **webpack**: ([Readme](https://github.com/webpack/webpack)) Main compiler logic for project resources.
* **webpack-dev-server**: ([Documentation](http://webpack.github.io/docs/webpack-dev-server.html)) Live reloading server for webpack.
* **babel-core**: ([Documentation](http://babeljs.io/docs/usage/api/)) Babel compiler core.
* **babel-loader**: ([Readme](https://github.com/babel/babel-loader)) Allows to transpile Javascript files using Babel and Webpack.
* **babel-preset-es2015**: ([Readme](https://github.com/babel/babel/tree/master/packages/babel-preset-es2015)) Babel preset for javascript ES5.
* **babel-preset-react**: Babel preset for React (including JSX).

**Notes**
* Babel implementation for javascript < ES6 compliant has not yet been successfully implemented and tested. For this reason, the included Babel packages found above may change in the future.

## Miscellaneous

> Consisting of members or elements of different kinds; of mixed character; Having various qualities, aspects, or subjects... It's where all the misfit packages go, okay?

* **path**: ([Documentation](https://nodejs.org/docs/latest/api/path.html)) Standalone utilities for working with file and directory paths.