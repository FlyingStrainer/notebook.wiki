# Start development

## Obtain files
```bash
clone https://github.com/FlyingStrainer/notebook.git
cd notebook/app/
npm install
cd functions
npm install
cd ..
```

## Start work on a feature
```bash
git checkout -b <branch>
```

Where `<branch>` is the name of the feature you are adding.


If you are new to React apps, skim the app README to get a general idea how to contribute to the repository.

## Merging branch back into master
When pushing your commits to the repository, submit a pull request instead of pushing directly to master. Do this by running

```bash
git checkout master
git merge --no-ff <branch>
git push
```

This allows code to be reviewed before it is permanently added to the repo.