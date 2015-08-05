###Install
```bash
npm init

npm install --save react
nmp install webpack -g
npm install babel-loader --save-dev

bower init
bower install bootstrap --save
```

### Create **webpack.config.js file**
```js
module.exports = {
    entry: "./app/components/Main.js",
    output: "./public/bundle.js",
    module: {
        loaders: [
             {
                  test: /\.jsx?$/,
                  exclude: /(node_modules|bower_components)/,
                  loader: 'babel'                
             }
        ]
    }
};
```

### Create Main.js file
```js
var React = require('react');

// Create a react component by using createClass() method
var Mian = React.createClass({
   //render function tell what to show
   render: function(){
      return (
             <div>
                Hello World
            </div>       
      )
   }
});

//What to show -- Main, where to show #app
React.render(<Main />, document.getElementById('app'));
```

### Run
```bash
webpack -w
```