To publish/update gh-pages files (it's recommended to have a separate clone for that):

```
$ git checkout gh-pages // go to the gh-pages branch
$ git checkout origin/master -- src/ examples/ inspector/ // add/update some files with changes from master branch
$ git commit -m "Update shumway files from master"
$ git push origin gh-pages // push the gh-pages branch changes to GitHub Pages
```

(per http://oli.jp/2011/github-pages-workflow/ and https://gist.github.com/2831211)