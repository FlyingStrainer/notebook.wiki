## Lint guidelines

If you think a rule is stupid, message Jarett on Slack.

* Do not push if you have an lint error.
* Try to remove warnings before pushing.

## How to lint

lint all files: `npm run lint`

use eslint directly: `./node_modules/.bin/eslint`

## Sample lints

```
./node_modules/.bin/eslint src                 # lint all files
./node_modules/.bin/eslint --quiet src         # lint all files no warnings
./node_modules/.bin/eslint src/index.js        # lint index.js
./node_modules/.bin/eslint --fix src/index.js  # lint and fix index.js
```

See eslint docs for more help.

* Unknown/confusing rule
  1. go to https://eslint.org/docs/user-guide/configuring
  1. type the rule into the search

