### Install:
```bash
npm install --save reactfire firebase
````

### Code:

Add `ReactFireMixin` to the mixin props. Then we can use reactfire function from `this`.

In `componentDidMount` we can init reactfire and bindAsArry or bindAsObject.
Then in `componentWillUnmount`, we unbind it.

`this.bindAsArray(childRef, 'notes');` this notes realtes to `notes: ['note1', 'note2'],` state.

```js
ReactFireMixin = require('reactfire'),
Firebase = require('firebase');

var Profile = React.createClass({
    //What a mix-in does is it basically takes your component state and adds some properties to it.
    mixins: [Router.State, ReactFireMixin], //Router.state is going to allow us to query the route parameter and get that specific username that we're wanting.
    getInitialState: function() {
        return {
            notes: ['note1', 'note2'],
            bio: {name: 'zhentian'},
            repos: [1,2,3,4]
        }
    },
    componentDidMount: function() {
        //Here is where you're going to want to do all your AJAX requests.
        // It's where you're going to want to set up all your Firebase listeners.
        this.ref = new Firebase('https://github-note-taker.firebaseio.com/');
        var childRef = this.ref.child(this.getParams().username);
        this.bindAsArray(childRef, 'notes');
    },
    componentWillUnmount: function() {
       // this.unbind('notes');
    }
});

```

