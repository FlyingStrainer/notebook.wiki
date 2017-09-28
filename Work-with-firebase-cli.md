
##Install firebase-tools
```
$ firebase --version
3.12.0
$ npm install -g firebase-tools
...
```

##Check for VENote

Check if VENote is already the default project
```
$ firebase use
Active Project: default (vent-91586)

Project aliases for /path/to/notebook/app:

* default (vent-91586)

Run firebase use --add to define a new project alias.
```

If it's not, check if you have project permissions and add VENote as the default project.
```
$ firebase list
┌──────────────────────┬───────────────────────┬─────────────┐
│ Name                 │ Project ID / Instance │ Permissions │
├──────────────────────┼───────────────────────┼─────────────┤
│ VENote               │ vent-91586            │ Owner       │ <- check for this
├──────────────────────┼───────────────────────┼─────────────┤
│ test-project         │ test-project          │ Owner       │
└──────────────────────┴───────────────────────┴─────────────┘

$ firebase use --add
? Which project do you want to add? (Use arrow keys)
❯ vent-91586
  test-project
```

## Add VENote to the project
1. Go to https://console.firebase.google.com/
1. Click "VENote"
1. Click "Add Firebase to your web app"
1. Copy the text between the <script> tags
```javascript
// Initialize Firebase
var config = {
...
};
firebase.initializeApp(config);
```
1. 