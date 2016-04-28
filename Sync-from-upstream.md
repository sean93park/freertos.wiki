### Sync from upstream

```
git svn fetch
git svn rebase
git push origin --all
```


#### import new tags
```
# list new tags
git branch -a
(git branch -r)

# make a tag from remote (svn) tag
git tag (tag_name) refs/remotes/tags/(tag_name)

# push to  github
git push origin --tags
```
