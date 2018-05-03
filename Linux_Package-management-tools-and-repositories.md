# Common

Two common package management tools are
* RPM
* Debian

# Others

RPM packages use the local files with the text-mode `rpm`command to install

To use online network repository, other tools exist:
* RedHat, CentOS, Fedora:
  * Text-mode YUM
  * GUI based front end version like YUMEX
* SUSE Enterprise, OpenSUSE
  * zyper for commandline
  * YAST for GUI based installs
* Mandriva - uses a text mode tool known s `urpmi` and then for GUI `RPM DRAKE`

# Yum repo

* Subscribed repos are recorded here???

```shell
ls /etc/yum.repos.d/

#total 36
#drwxr-xr-x.  2 root root  149 May  3 03:39 ./
#drwxr-xr-x. 80 root root 8192 May  3 03:39 ../
#-rw-r--r--   1 root root 2424 May  2 16:36 docker-ce.repo
#-rw-r--r--.  1 root root  951 Oct  2  2017 epel.repo
#-rw-r--r--.  1 root root 1050 Oct  2  2017 epel-testing.repo
#-rw-r--r--.  1 root root  581 Mar 14 20:37 google-cloud.repo
#-rw-r--r--.  1 root root 3605 Oct  1  2017 rh-cloud.repo
#-rw-r--r--   1 root root  603 May  2 09:22 runner_gitlab-runner.repo
```