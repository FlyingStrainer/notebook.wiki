Check for firebase-tools
```bash
$ firebase --version
3.12.0
```

Install firebase-tools
```bash
$ npm install -g firebase-tools
```

Check for VENote
```bash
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
```bash
$ firebase use --add
? Which project do you want to add? (Use arrow keys)
❯ <project id>
  test-project
```