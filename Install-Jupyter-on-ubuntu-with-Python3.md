# [Jupyter](http://jupyter.org ) Install Guide 

* Edit /etc/apt/sources.list with this and run 'sudo apt-get update'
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

* Install python3 and dev packages
  ```shell
$> sudo apt-get install python3 python3.4-dev
```

* Install Pip command 
  * Install Guide : https://pip.pypa.io/en/stable/installing/

* Install Virtualenv
  * http://virtualenv.readthedocs.org/en/latest/installation.html

* Create virtual environment with **_python 3.4_**
  ```shell
$> virtualenv --python=python3 py34_env
```
  * virtualenv : A command 
  * --python=python3 : Python version to use
  * py34_env : A directory name to be created

* Activate a virtual environment 
  ```shell
$> cd py34_env
$> bin/activate
```

* Install jupyter 
  ```
$> pip install jupyter
```