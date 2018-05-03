[[_TOC_]]

## See server info

```
hostnamectl
```

### Symlink

* Create
```
ln -s /path/to/file /path/to/symlink
```

* Update
```
ln -sf /path/to/file /path/to/symlink
```

* Delete

Treat the symlink as a file
```
rm /path/to/symlink
```

### Show current location and git branch

Add into `~/.bash_profile`
```
parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \[\033[32m\]\w\[\033[33m\]\$(parse_git_branch)\[\033[00m\] $ "
```

### See ID of a user

```shell
id -u apache
```

### Add users to a group

```
usermod -a -G <group> <username>
```

### See group of user

```
groups <username>