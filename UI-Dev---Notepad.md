```
mkdir -p sandbox1/src
cd sandbox1
```
-----------
```
npm init -y
```
-----------
webpack: https://webpack.js.org/concepts/

At its core, webpack is a static module bundler for modern JavaScript applications. When webpack processes your application, it internally builds a dependency graph which maps every module your project needs and generates one or more bundles.
```
npm i webpack --save-dev
npm i webpack-cli --save-dev
```
update package.json:
```
"scripts": {
  "build": "webpack --mode production"
}
```
-----------

babel: https://babeljs.io/
https://babeljs.io/docs/en/index.html

Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards compatible version of JavaScript in current and older browsers or environments

And that transformation is called transpiling. Webpack doesn’t know how to transform ES6 JavaScript to ES5 but it has this concept of loaders: think of them as of transformers. A webpack loader takes something as the input and produces something else as the output.

babel-loader is the Webpack loader responsible for taking in the ES6 code and making it understandable by the browser of choice.

babel preset env for compiling Javascript ES6 code down to ES5 (please note that babel-preset-es2015 is now deprecated)
babel preset react for compiling JSX and other stuff down to Javascript
```
npm i @babel/core babel-loader @babel/preset-env @babel/preset-react --save-dev
```
Create a new file named .babelrc inside the project folder:
```
{
  "presets": ["@babel/preset-env", "@babel/preset-react"]
}
```
Create a file named webpack.config.js and fill it like the following:
```
module.exports = {
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader"
        }
      }
    ]
  }
};
```
------------------------
React:
```
npm i react react-dom --save-dev
npm i prop-types --save-dev

mkdir -p src/js/components/{container,presentational}
touch src/js/components/container/FormContainer.jsx,
``` with below content,
```
import React, { Component } from "react";
import ReactDOM from "react-dom";
import Input from "../presentational/Input.jsx";
class FormContainer extends Component {
  constructor() {
    super();
    this.state = {
      seo_title: ""
    };
    this.handleChange = this.handleChange.bind(this);
  }
  handleChange(event) {
    this.setState({ [event.target.id]: event.target.value });
  }
  render() {
    const { seo_title } = this.state;
    return (
      <form id="article-form">
        <Input
          text="SEO title"
          label="seo_title"
          type="text"
          id="seo_title"
          value={seo_title}
          handleChange={this.handleChange}
        />
      </form>
    );
  }
}
export default FormContainer;

```
```
touch src/js/components/presentational/Input.jsx
```
with below content,
```
import React from "react";
import PropTypes from "prop-types";
const Input = ({ label, text, type, id, value, handleChange }) => (
    <div className="form-group">
        <label htmlFor={label}>{text}</label>
        <input
            type={type}
            className="form-control"
            id={id}
            value={value}
            onChange={handleChange}
            required
        />
    </div>
);
Input.propTypes = {
    label: PropTypes.string.isRequired,
    text: PropTypes.string.isRequired,
    type: PropTypes.string.isRequired,
    id: PropTypes.string.isRequired,
    value: PropTypes.string.isRequired,
    handleChange: PropTypes.func.isRequired
};
export default Input;
```
webpack expects the entry point to be ./src/index.js. 
```
touch src/index.js
```
Create the file and place an import directive into it for requiring the container component:
```
import FormContainer from "./js/components/container/FormContainer.jsx";

```
With this in place we’re ready to create our bundle by running:
```
npm run build
```

The bundle will be placed into
```
./dist/main.js
```
Including the bundle into an HTML page:
To display the React form Webpack is to produce an HTML page. 
The resulting bundle will be placed inside a script tag.
Webpack needs two additional components for processing HTML: html-webpack-plugin and html-loader.

```
npm i html-webpack-plugin html-loader --save-dev
```
Then update the webpack configuration:
```
const HtmlWebPackPlugin = require("html-webpack-plugin");
module.exports = {
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader"
        }
      },
      {
        test: /\.html$/,
        use: [
          {
            loader: "html-loader"
          }
        ]
      }
    ]
  },
  plugins: [
    new HtmlWebPackPlugin({
      template: "./src/index.html",
      filename: "./index.html"
    })
  ]
};
```
Create an HTML file into ./src/index.html:
```
touch src/index.html
```
Content sample:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-beta.2/css/bootstrap.min.css" >
    <title>How to set up React, Webpack, and Babel</title>
</head>
<body>
    <div class="container">
        <div class="row mt-5">
            <div class="col-md-4 offset-md-1">
                <p>Create a new article</p>
                <div id="create-article-form">
                    <!-- form -->
                </div>
            </div>
        </div>
    </div>
</body>
</html>
```
Finally, for React component to hook itself into the id "create-article-form",
open up ./src/js/components/container/FormContainer.jsx and add the following at the bottom of the file:
```
const wrapper = document.getElementById("create-article-form");
wrapper ? ReactDOM.render(<FormContainer />, wrapper) : false;
```

Re-build with:
```
npm run build
```

Open up  ./dist/index.html in your browser: you should see the React form

------------
webpack dev server:
We don’t want to type npm run build every time a file is changed.
Configure to have a development server up and running. 
Once configured webpack will launch the application inside a browser. 
Also, every a file is modified and saved, webpack web server will automagically refresh the browser’s window.
To set up webpack dev server install the package with:
```
npm i webpack-dev-server --save-dev
```
Update package.json to add the start script:
```
"scripts": {
  "start": "webpack-dev-server --open --mode development",
  "build": "webpack --mode production"
}
```
Now start,
```
npm start
```
