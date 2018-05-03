[[_TOC_]]

## See server info

```shell
hostnamectl

#anhpham89@testing ~ $ hostnamectl
#   Static hostname: testing
#         Icon name: computer-vm
#           Chassis: vm
#        Machine ID: 844cfea502c81101d18072e98abe915b
#           Boot ID: ace7eb02b53d4488bb96038ff139ed4d
#    Virtualization: kvm
#  Operating System: Red Hat Enterprise Linux Server 7.5 (Maipo)
#       CPE OS Name: cpe:/o:redhat:enterprise_linux:7.5:GA:server
#            Kernel: Linux 3.10.0-862.el7.x86_64
#      Architecture: x86-64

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