Instead of showing our Home, we want to show Profile when user did search.

And in the profile, we have three part to show,

1. User Profile -- Github/UserProfile.js
2. Repos -- Github/Repos.js
3. Notes -- notes/Notes.js

So the idea is in the routes.js we render profile.js, and in profile.js, those three children components are defined.

routes.js:

Pass the params by `path="profile/:username"`

```
var React = require('react'),
    Main = require('../components/Main'),
    Home = require('../components/Home'),
    Profile = require('../components/Profile'),
    Router = require('react-router'),
    DefaultRoute = Router.DefaultRoute,
    Route = Router.Route;

//In main route, we may have more routers, if none of those routes match,
//DefaultRoute will be rendered, then Home module will be displayed.
module.exports = (
    <Route name="app" path="/" handler={Main}>
        <Route name="profile" path="profile/:username" handler={Profile} />
        <DefaultRoute handler={Home} />
    </Route>
);
```

profile.js

In order to query the url params, we need to add mixins: `[Router.State]`.

Get username by `this.getParams().username`, which is defined in `path="profile/:username"``.

```js
var React = require('react'),
    Router = require('react-router'),
    UserProfile = require('./Github/UserProfile'),
    Repos = require('./Github/Repos'),
    Notes = require('./notes/Notes');

var Profile = React.createClass({
    //What a mix-in does is it basically takes your component state and adds some properties to it.
    mixins: [Router.State],
    getInitialState: function() {
        return {
            notes: ['note1', 'note2'],
            bio: {name: 'zhentian'},
            repos: [1,2,3,4]
        }
    },
    render: function() {
        var username = this.getParams().username;
        return (
            <div className="row">
                <div className="col-md-4">
                    <UserProfile username={username} bio={this.state.bio}/>  <!-- pass username & bio to the child props -->
                </div>
                <div className="col-md-4">
                    <Repos username={username} repos={this.state.repos} />
                </div>
                <div className="col-md-4">
                    <Notes username={username} notes={this.state.notes} />
                </div>
             </div>
        )
    }
});

module.exports = Profile;
```


UserProfiles.js

```js
var React = require('react'),
    Router = require('react-router');

//{this.props.username} username is getting from profile.js <UserProfile username={username} bio={this.state.bio}/>
//profile.js is parent, UserProfile.js is child, the child receive the state from parent by props
var UserProfile = React.createClass({
    render: function(){
        return (
            <div>
                USER PROFILE<br/>
                username: {this.props.username}<br/>
                bio: {this.props.bio}<br/>
            </div>
        )
    }
});

module.exports = UserProfile;
````