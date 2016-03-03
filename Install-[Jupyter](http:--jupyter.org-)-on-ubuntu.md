1. Edit /etc/apt/sources.list with this
```shell
#------------------------------------------------------------------------------#
#                            OFFICIAL UBUNTU REPOS                             #
#------------------------------------------------------------------------------#


###### Ubuntu Main Repos
deb http://kr.archive.ubuntu.com/ubuntu/ trusty main restricted universe multiverse
deb-src http://kr.archive.ubuntu.com/ubuntu/ trusty main restricted universe multiverse

###### Ubuntu Update Repos
deb http://kr.archive.ubuntu.com/ubuntu/ trusty-security main restricted universe multiverse
deb http://kr.archive.ubuntu.com/ubuntu/ trusty-updates main restricted universe multiverse
deb http://kr.archive.ubuntu.com/ubuntu/ trusty-proposed main restricted universe multiverse
deb http://kr.archive.ubuntu.com/ubuntu/ trusty-backports main restricted universe multiverse
deb-src http://kr.archive.ubuntu.com/ubuntu/ trusty-security main restricted universe multiverse
deb-src http://kr.archive.ubuntu.com/ubuntu/ trusty-updates main restricted universe multiverse
deb-src http://kr.archive.ubuntu.com/ubuntu/ trusty-proposed main restricted universe multiverse
deb-src http://kr.archive.ubuntu.com/ubuntu/ trusty-backports main restricted universe multiverse

###### Ubuntu Partner Repo
deb http://archive.canonical.com/ubuntu trusty partner
deb-src http://archive.canonical.com/ubuntu trusty partner

###### Ubuntu Extras Repo
deb http://extras.ubuntu.com/ubuntu trusty main
deb-src http://extras.ubuntu.com/ubuntu trusty main
```
You can generate your **_sources.list_** on https://repogen.simplylinux.ch/generate.php
1. sdfsfd
ㅁㄴㅇㄹ