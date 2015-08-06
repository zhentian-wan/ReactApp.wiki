### Create a new entery

We create a app.js for router, and change webpack.config.js to:
```js
module.exports = {
    entry: "./app/app.js",
    output: {
        filename: "public/bundle.js"
    },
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

app.js:
```js
var React = require('react'),
    Router = require('react-router'),
    routers = require('./config/routes');

Router.run(routers, function(Root) {
    React.render(<Root />, document.getElementById('app'));
});
```

Main.js

Here we have `<RouteHandler />` which functional like AngularJS ng-view / ui-view.  

```js
var React = require('react'),
    RouteHandler = require('react-router').RouteHandler;

//<RouteHandler /> will be swapped out, replace with whatever going to be passed in
//it is just like ng-view in AngularJS
var Main = React.createClass({
    render: function(){
        return (
            <div className="main-container">
                <nav className="navbar navbar-default" role="navigation">
                    <div className="col-sm-7 col-sm-offset-2" style={{marginTop: 15}}>
                        MENU
                    </div>
                </nav>
                <div className="container">
                    <RouteHandler />
                </div>
            </div>
        )
    }
});

module.exports = Main;
```

config/routes.js

In `<Route></Route>` if there is no other <Route> passed in, it will use DefaultRoute to display the content, here our default route is {Home}. And it bind to the root path (/)

```js
var React = require('react'),
    Main = require('../components/Main'),
    Home = require('../components/Home'),
    Router = require('react-router'),
    DefaultRoute = Router.DefaultRoute,
    Route = Router.Route;

//In main route, we may have more routers, if none of those routes match,
//DefaultRoute will be rendered, then Home module will be displayed.
module.exports = (
    <Route name="app" path="/" handler={Main}>
        <DefaultRoute handler={Home} />
    </Route>
);
```


