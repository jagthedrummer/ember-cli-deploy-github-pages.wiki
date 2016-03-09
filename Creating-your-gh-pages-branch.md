First you need to create a branch for your deployment.

```bash
$ cd repository

$ git checkout --orphan gh-pages
# Creates our branch, without any parents (it's an orphan!)
Switched to a new branch 'gh-pages'

$ git rm -rf .
```

Now you need to add a `.gitignore` file that contains the following:

```
node_modules
bower_components
tmp
```

If your git remote already has a `gh-pages` branch, but it is missing locally, you can do:

```
$ git checkout --track -b gh-pages origin/gh-pages
```


For more info about creating a gh-pages branch, you can see the GitHub documenation here <https://help.github.com/articles/creating-project-pages-manually/>