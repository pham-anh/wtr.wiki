# About

This command is to add, enable, disable repositories

# Commands

* Add a repo

```shell
anhpham89@testing ~ $ sudo yum-config-manager --add-repo \
https://download.docker.com/linux/centos/docker-ce.repo
# adding repo from: https://download.docker.com/linux/centos/docker-ce.repo
# grabbing file https://download.docker.com/linux/centos/docker-ce.repo to /etc/yum.repos.d/docker-ce.rep
# repo saved to /etc/yum.repos.d/docker-ce.repo
```

* Enable a repo

```shell
anhpham89@testing ~ $ sudo yum-config-manager --enable docker-ce-edge
# ======================================== repo: docker-ce-edge =========================================
# [docker-ce-edge]
# async = True
# bandwidth = 0
# base_persistdir = /var/lib/yum/repos/x86_64/7Server
# baseurl = https://download.docker.com/linux/centos/7/x86_64/edge
# cache = 0
# cachedir = /var/cache/yum/x86_64/7Server/docker-ce-edge
# check_config_file_age = True
# compare_providers_priority = 80
# cost = 1000
# deltarpm_metadata_percentage = 100
# deltarpm_percentage =
 enabled = 1 # 1 means enabled
# enablegroups = True
# exclude =
# failovermethod = priority
# ftp_disable_epsv = False
# gpgcadir = /var/lib/yum/repos/x86_64/7Server/docker-ce-edge/gpgcadir
# gpgcakey =
# gpgcheck = True
# gpgdir = /var/lib/yum/repos/x86_64/7Server/docker-ce-edge/gpgdir
# gpgkey = https://download.docker.com/linux/centos/gpg
# hdrdir = /var/cache/yum/x86_64/7Server/docker-ce-edge/headers
# http_caching = all
# includepkgs =
# ip_resolve = ipv4
# keepalive = True
# keepcache = False
# mddownloadpolicy = sqlite
# mdpolicy = group:small
# mediaid =
# metadata_expire = 21600
# metadata_expire_filter = read-only:present
# metalink =
# minrate = 0
# mirrorlist =
# mirrorlist_expire = 86400
# name = Docker CE Edge - x86_64
# old_base_cache_dir =
# password =
# persistdir = /var/lib/yum/repos/x86_64/7Server/docker-ce-edge
# pkgdir = /var/cache/yum/x86_64/7Server/docker-ce-edge/packages
# proxy = False
# proxy_dict =
# proxy_password =
# proxy_username =
# repo_gpgcheck = False
# retries = 10
# skip_if_unavailable = False
# ssl_check_cert_permissions = True
# sslcacert =
# sslclientcert =
# sslclientkey =
# sslverify = True
# throttle = 0
# timeout = 30.0
# ui_id = docker-ce-edge/x86_64
# ui_repoid_vars = releasever,
#     basearch
# username =
```

* Disable a repo

```shell
anhpham89@testing ~ $ sudo yum-config-manager --disable docker-ce-edge
# ======================================== repo: docker-ce-edge =========================================
# [docker-ce-edge]
# async = True
# bandwidth = 0
# base_persistdir = /var/lib/yum/repos/x86_64/7Server
# baseurl = https://download.docker.com/linux/centos/7/x86_64/edge
# cache = 0
# cachedir = /var/cache/yum/x86_64/7Server/docker-ce-edge
# check_config_file_age = True
# compare_providers_priority = 80
# cost = 1000
# deltarpm_metadata_percentage = 100
# deltarpm_percentage =
 enabled = 0 # 0 means disabled
# enablegroups = True
# exclude =
# failovermethod = priority
# ftp_disable_epsv = False
# gpgcadir = /var/lib/yum/repos/x86_64/7Server/docker-ce-edge/gpgcadir
# gpgcakey =
# gpgcheck = True
# gpgdir = /var/lib/yum/repos/x86_64/7Server/docker-ce-edge/gpgdir
# gpgkey = https://download.docker.com/linux/centos/gpg
# hdrdir = /var/cache/yum/x86_64/7Server/docker-ce-edge/headers
# http_caching = all
# includepkgs =
# ip_resolve = ipv4
# keepalive = True
# keepcache = False
# mddownloadpolicy = sqlite
# mdpolicy = group:small
# mediaid =
# metadata_expire = 21600
# metadata_expire_filter = read-only:present
# metalink =
# minrate = 0
# mirrorlist =
# mirrorlist_expire = 86400
# name = Docker CE Edge - x86_64
# old_base_cache_dir =
# password =
# persistdir = /var/lib/yum/repos/x86_64/7Server/docker-ce-edge
# pkgdir = /var/cache/yum/x86_64/7Server/docker-ce-edge/packages
# proxy = False
# proxy_dict =
# proxy_password =
# proxy_username =
# repo_gpgcheck = False
# retries = 10
# skip_if_unavailable = False
# ssl_check_cert_permissions = True
# sslcacert =
# sslclientcert =
# sslclientkey =
# sslverify = True
# throttle = 0
# timeout = 30.0
# ui_id = docker-ce-edge/x86_64
# ui_repoid_vars = releasever,
#    basearch
# username =
```

# Refs

Sample commands copied from https://docs.docker.com/install/linux/docker-ce/centos