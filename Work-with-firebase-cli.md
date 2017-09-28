
We don't currently have a production database, but if you want to test out a new feature, try it out on a new firebase project first.

## Install firebase-tools and login
```
$ npm install -g firebase-tools
$ firebase --version
3.12.0
$ firebase login --no-localhost
...
```
You will then be prompted to login from another browser and provide an authentication code. Do so

## Check for VENote
Navigate to ./notebook/app and 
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
1. Create file src/fire.js
    ```javascript
    // Initialize Firebase
    import firebase from 'firebase'
    var config = { /* COPY THE ACTUAL CONFIG FROM FIREBASE CONSOLE */
      apiKey: "unreadablestuff",
      authDomain: "your-domain-name.firebaseapp.com",
      databaseURL: "https://your-domain-name.firebaseio.com",
      storageBucket: "your-domain-name.appspot.com",
      messagingSenderId: "123123123123"
    };
    var fire = firebase.initializeApp(config);
    export default fire;
    ```
    Make sure that it doesn't show in `git status` so that you don't expose your apiKey to the public.