[[_TOC_]]

## Cannot access page via `controller/action`

### How

The following error keeps appearing

```
Not Found
The requested URL /xxx/controller/action was not found on this server.
```

### It is because the setting of httpd

#### 1. Check `mod_rewrite`

```
httpd -M
```

If see the line `rewrite_module(shared)` then it is enabled. If not, need to enable it.

#### 2. Next, check `AllowOverwrite` for directory `/var/www/html` (the document root)

Need to be `AllowOverwrite All`

```
[...]
<Directory "/var/www/html">
Options Indexes FollowSymLinks # by the way, need this on for symlink use

AllowOverride All
```

#### See more
* https://fuelphp.com/docs/installation/instructions.html#/url_rewriting
* https://www.digitalocean.com/community/tutorials/how-to-set-up-mod_rewrite-for-apache-on-centos-7
* https://stackoverflow.com/a/5758551