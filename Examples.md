# Before you do anything:

Before trying to run any of these examples, take note of the configuration requirements for any KISSCPP based application.

There is a bare bones minimum of environment setup required for even the simplest KISSCPP application to run.

First, for the sake of simplicity, install the required boost libraries.

Executing:
```
sudo apt-get install libboost-all-dev
```
Is about the simplest way to make sure you have everything you need.

Sorry, I don't know the equivalent command for RPM based systems.

The examples use automake and associate tools, if you don't have them installed yet, do so with:

```
sudo apt-get install autoconf
sudo apt-get install automake
```

Obviously you'll also need g++, I've not tested compiling **kisscpp** with any other compiler, but if you can compile c++ programs you should be golden ... with the exception of Windows.

**At this time, KISSCPP does not work on Windows.**
I've not touched a Windows computer since the late 1990's, and I simply don't have the resources to get things going with that OS. Your help would be more then welcome should you have the resources to do so.

From this point, you can make and install the KISSCPP library:
In the directory where you cloned the repository:
```
./autogen.sh
./configure
./make
./sudo make install
```
Should get you to the point where you have the kisscpp library installed.

# Problems with linking
If you run into a problem linking to the library, find where it's installed (/usr/local/lib for me) and change to that directory, then:
```
sudo ln -s libkisscpp-0.5.so.1.0.0 libkisscpp.so
```

# Configuration
At this point, you still have to sort out the configuration files for **kisscpp** based applications.

A brief explanation follows, but for full details the ["Configuration and configuration files"](https://github.com/TheLastCylon/kisscpp/wiki/Configuration-and-configuration-files.) section of this wiki should be carefully examined.

The following assumes you have cloned the **kisscpp** repository in your home directory.

Create a root directory for **kisscpp** as well as directories for configuration, logging, lock files and caches.

```
mkdir kisscpp
cd kisscpp
mkdir cache
mkdir cache
mkdir cache

KCPP_CACHE_ROOT=/home/bothadj/kisscpp/cache/
KCPP_CFG_ROOT=/home/bothadj/kisscpp/conf/
KCPP_LOCK_DIR=/home/bothadj/kisscpp/lock/
KCPP_LOG_ROOT=/home/bothadj/kisscpp/log/
KCPP_QUE_ROOT=/home/bothadj/kisscpp/cache/



```



- A simple echo example