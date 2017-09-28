Check for firebase-tools
```
$ firebase --version
3.12.0
```

Install firebase-tools
```
$ npm install -g firebase-tools
```

Check for VENote
```
$ firebase list
┌──────────────────────┬───────────────────────┬─────────────┐
│ Name                 │ Project ID / Instance │ Permissions │
├──────────────────────┼───────────────────────┼─────────────┤
│ VENote               │ <project id>          │ Owner       │ <- check for this
├──────────────────────┼───────────────────────┼─────────────┤
│ test-project         │ test-project          │ Owner       │
└──────────────────────┴───────────────────────┴─────────────┘
```

Add VENote as the default project
```
$ firebase use --add
? Which project do you want to add? (Use arrow keys)
❯ <project id>
  test-project
```

Add VENote to the project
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
