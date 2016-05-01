### Sync from upstream
to my sync folder
```
cd ~/usbdisk/x86/github/sean93park/freertos.svn2github/freertos.code
```

sync
```
git svn fetch
git svn rebase
git push origin --all
```

#### Import new tags
```
# list new tags
git branch -a
(git branch -r)

# make a tag from remote (svn) tag
git tag (tag_name) refs/remotes/tags/(tag_name)
# for example,
git tag V9.0.0rc2 refs/remotes/tags/V9.0.0rc2

# push to  github
git push origin --tags
```

#### Old way (?)
```
git checkout tags/V8.2.2
git tag "V8.2.2"
git push origin --tags
```
