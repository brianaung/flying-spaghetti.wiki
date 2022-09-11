### git commands for when changing files and pushing to github

```
git pull

/* make changes to <filename> */

git add <filename>
git commit -m 'commit message'

// use this instead of git push
git pull --rebase

if conflict:
    manually fix conflicts
    git rebase --continue
    git push
else:
    git push
```