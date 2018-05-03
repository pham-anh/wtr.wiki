# Some yum commands

## 1. Check if a command is installed somewhere

```
which nano
whereis nano
```

## 2. Yum repo files is in `/etc/yum.repos.d/`:
* `centos-base.repo`
* `centos-debuginfo.rep`
* `centos-media.rep`
* `centos-vault.repo`

```shell
which nano
whereis nano
yum remove nano
yum install nano
yum update # update all packages
yum search apache2 # online search for a package information
yum install apache2
yum check-update httpd
yum upgrade
yum deplist httpd # search for dependencies of httpd
yum clean packages # remove remaining (left) dependencies of removed packages
yum clean all # clean temp files that are remaning (left)
```

# 3. Some rpm commands

```shell
whereis nano
rpm -q nano # query for a package (here is nano)
rpm -qi nano # query for much more information
rpm -e nano # uninstall package nano
rpm -qR nano # remove nano's dependencies as well
```
