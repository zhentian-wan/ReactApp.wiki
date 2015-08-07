In Notes.js, there is a component called addNote, which user can type message in a input text box then click submit button to send message to the Firebase.

profile.js:

```js
var React = require('react'),
    Router = require('react-router'),
    UserProfile = require('./Github/UserProfile'),
    Repos = require('./Github/Repos'),
    Notes = require('./notes/Notes'),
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
    handleAddNote: function(newNote) {
      this.ref.child(this.getParams().username).set(this.state.notes.concat([newNote]));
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
    },
    render: function() {
        var username = this.getParams().username;
        return (
            <div className="row">
                <div className="col-md-4">
                    <UserProfile username={username} bio={this.state.bio}/>
                </div>
                <div className="col-md-4">
                    <Repos username={username} repos={this.state.repos} />
                </div>
                <div className="col-md-4">
                    <Notes
                        username={username}
                        notes={this.state.notes}
                        addNote={this.handleAddNote}/>
                </div>
             </div>
        )
    }
});
```

Note.js:

```js
var React = require('react'),
    Router = require('react-router'),
    NoteList = require('./Noteslist'),
    AddNote = require('./AddNote');

var Notes = React.createClass({
    propTypes: {
        username: React.PropTypes.string.isRequired,
        notes: React.PropTypes.array.isRequired,
        addNote: React.PropTypes.func.isRequired
    },
    render: function(){
        return (
            <div>
                <h3>Notes for {this.props.username}</h3>
                <AddNote
                    username={this.props.username}
                    addNote={this.props.addNote}/>
                <NoteList notes={this.props.notes} />
            </div>
        )
    }
});

module.exports = Notes;
```

AddNote.js
```js
var React = require('react');

var AddNote = React.createClass({
    propTypes: {
        username: React.PropTypes.string.isRequired,
        addNote: React.PropTypes.func.isRequired
    },
    handleSubmit: function() {
        var newNote = this.refs.note.getDOMNode().value;
        this.refs.note.getDOMNode().value = '';
        this.props.addNote(newNote);
    },
    render: function() {
        return (
            <div className="input-group">
                <input type="text" className="form-control" ref="note" placeholder="Add New Note"/>
                <span className="input-group-btn">
                  <button className="btn btn-default" type="button" onClick={this.handleSubmit}> Submit</button>
                </span>
            </div>
        )
    }
});

module.exports = AddNote;
```

Profile.js defines all the staff related to Notes.
```js
                    <Notes
                        username={username}
                        notes={this.state.notes}
                        addNote={this.handleAddNote}/>
```
Including notes and addNote function. Then notes passed to NoteList to display, addNote passed to AddNote.js to display and handle the addNote function.