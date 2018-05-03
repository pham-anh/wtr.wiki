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

## List all (subscribed) repos

```shell
anhpham89@testing ~ $ yum repolist all
#Repo rhui-rhel-7-server-rhui-extras-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-7-server-rhui-extras-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-7-server-rhui-extras-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#Repo rhui-rhel-7-server-rhui-optional-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-7-server-rhui-optional-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-7-server-rhui-optional-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#Repo rhui-rhel-7-server-rhui-rh-common-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-7-server-rhui-rh-common-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-7-server-rhui-rh-common-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#Repo rhui-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#Repo rhui-rhel-7-server-rhui-supplementary-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-7-server-rhui-supplementary-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-7-server-rhui-supplementary-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#Repo rhui-rhel-ha-for-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-ha-for-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-ha-for-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#Repo rhui-rhel-rs-for-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-rs-for-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-rs-for-rhel-7-server-rhui-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#Repo rhui-rhel-server-rhui-rhscl-7-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/ca.crt
#Repo rhui-rhel-server-rhui-rhscl-7-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/product/content.crt
#Repo rhui-rhel-server-rhui-rhscl-7-rpms forced skip_if_unavailable=True due to: /etc/pki/rhui/key.pem
#repo id                                                          repo name                                                                               status
#!epel/x86_64                                                     Extra Packages for Enterprise Linux 7 - x86_64                                          enabled: 12,512
#epel-debuginfo/x86_64                                            Extra Packages for Enterprise Linux 7 - x86_64 - Debug                                  disabled
#epel-source/x86_64                                               Extra Packages for Enterprise Linux 7 - x86_64 - Source                                 disabled
#epel-testing/x86_64                                              Extra Packages for Enterprise Linux 7 - Testing - x86_64                                disabled
#epel-testing-debuginfo/x86_64                                    Extra Packages for Enterprise Linux 7 - Testing - x86_64 - Debug                        disabled
#epel-testing-source/x86_64                                       Extra Packages for Enterprise Linux 7 - Testing - x86_64 - Source                       disabled
#!google-cloud-compute                                            Google Cloud Compute                                                                    enabled:      9
#!google-cloud-sdk                                                Google Cloud SDK                                                                        enabled:    509
#!rhui-rhel-7-server-rhui-extras-rpms/x86_64                      Red Hat Enterprise Linux 7 Server - Extras from RHUI (RPMs)                             enabled:    814
#!rhui-rhel-7-server-rhui-optional-rpms/7Server/x86_64            Red Hat Enterprise Linux 7 Server - Optional from RHUI (RPMs)                           enabled: 14,944
#!rhui-rhel-7-server-rhui-rh-common-rpms/7Server/x86_64           Red Hat Enterprise Linux 7 Server - RH Common from RHUI (RPMs)                          enabled:    231
#!rhui-rhel-7-server-rhui-rpms/7Server/x86_64                     Red Hat Enterprise Linux 7 Server from RHUI (RPMs)                                      enabled: 20,127
#!rhui-rhel-7-server-rhui-supplementary-rpms/7Server/x86_64       Red Hat Enterprise Linux 7 Server - Supplementary from RHUI (RPMs)                      enabled:    255
#!rhui-rhel-ha-for-rhel-7-server-rhui-rpms/7Server/x86_64         Red Hat Enterprise Linux High Availability (for RHEL 7 Server) (RPMs) from RHUI         enabled:    468
#!rhui-rhel-rs-for-rhel-7-server-rhui-rpms/7Server/x86_64         Red Hat Enterprise Linux Resilient Storage (for RHEL 7 Server) (RPMs) from RHUI         enabled:    559
#!rhui-rhel-server-rhui-rhscl-7-rpms/7Server/x86_64               Red Hat Software Collections RPMs for Red Hat Enterprise Linux 7 Server from RHUI       enabled:  9,466
#!runner_gitlab-runner/x86_64                                     runner_gitlab-runner                                                                    enabled:     15
#!runner_gitlab-runner-source                                     runner_gitlab-runner-source                                                             enabled:      0
#repolist: 59,909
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