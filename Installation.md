## Module Installation

`npm init `

Go through all of the prompts filling out whatever information you feel is appropriate and a package.json file should be generated. This will allow us to keep track of what node modules we need for future reference.

Now let’s install **React** and the **React DOM**:

```
npm install react --save
npm install react-dom --save
```

Next we will install **React Router** and **React Redux**:

```
npm install react-router --save
npm install redux --save
npm install react-redux --save
```

We will also need to install **Webpack** and the **Webpack development server** for serving our bundled JavaScript application. You may need to use “sudo” to install the dev server package globally.

```
npm install webpack --save-dev
sudo npm install webpack-dev-server -g
```

Now that our bundling tool is taken care of, we need a transpiler for interpreting our ES6 code. This is where **Babel** comes in. Let’s install the **babel-loader** and **babel-core packages** that we’ll use to work with Webpack, as well as the **ES2015** and **React presets** for loading the code that we’ll write.

```
npm install babel-loader --save-dev
npm install babel-core --save-dev
npm install babel-preset-es2015 --save-dev
npm install babel-preset-react --save-dev
```

## Environment Configuration

In your package.json file, remove the `scripts.test` value and replace it with the following:

```
...

"scripts": {
  "start": "webpack-dev-server --hot"
}

...
```

This will allow the **webpack** module to listen for changes to the app's code and rebuild as need be. This will also automatically refresh your page so the changes are reflected.

## Environment Setup

Recreate the following files at the root of your project. You can download the files [here](https://github.com/pvienneau/Reactjs/raw/master/installation/installation.zip).

**index.html**
```
<!DOCTYPE html>
<html lang = "en">
   <head>
      <meta charset = "UTF-8">
      <title>React App</title>
   </head>

   <body>
      <div id = "root"></div>
      <script src = "index.js"></script>
   </body>
</html>
```

**main.js**:
```
import React from 'react';
import ReactDOM from 'react-dom';
import App from './app/components/app.js';

ReactDOM.render((
  <App />
), document.getElementById('root'));
```

**webpack.config.js**:
```
var config = {
   entry: './main.js',

   output: {
      path:'./',
      filename: 'index.js',
   },

   devServer: {
      inline: true,
      port: 8001
   },

   module: {
      loaders: [
         {
            test: /\.jsx?$/,
            exclude: /node_modules/,
            loader: 'babel',

            query: {
               presets: ['es2015', 'react']
            }
         }
      ]
   }
}

module.exports = config;
```

**app/components/app.js**
```
import React from 'react';

const App = React.createClass({
  render: function() {
    return (
      <h1>Hello World</h1>
    );
  }
});

export default App;
```

## Common Installation Errors
`Refusing to install react-redux as a dependency of itself`
The module that's currently being installed may be sharing the same name with the package name specified in your *package.json* file. Confirm that your package name isn't causing a naming conflict.

## References
[Twillio Blog](https://www.twilio.com/blog/2015/08/setting-up-react-for-es6-with-webpack-and-babel-2.html)