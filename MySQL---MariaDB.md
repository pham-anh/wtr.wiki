[[_TOC_]]

### Create db

```shell
mysql> create database pac default character set utf8 default collate utf8_bin;
```

### Create user and grant privileges

```shell
mysql> GRANT ALL PRIVILEGES ON pac.* to pacuser@'%' IDENTIFIED BY 'pacuser'; # all access from any host
mysql> GRANT ALL PRIVILEGES ON pac.* to pacuser@'localhost' IDENTIFIED BY 'pacuser'; # and also the localhost
```

See more at: https://www.ibm.com/support/knowledgecenter/en/SSGSCT_9.1.3/install_guide/pac_createdbschema_mysql_noha.html