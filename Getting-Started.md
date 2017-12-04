# A bit of clarification
KISSCPP is way more than just a library. Its a standardised solution for C++ server side application development.

It is a solution that encompasses all the things I've found necessary for C++ based distributed systems across a variety of environments. It is intended to be used in large corporate environments, but has been proven quite useful, for me at least, in hobbyist applications that require high throughput and stability.

Staying true to it's primary function though, it does require a minimum environment to function in.

Below is a discussion on what those environmental requirements are and how to get things going for yourself, as fast as possible.

# Dependencies
You'll need g++, automake and related tools, as well as the boost libraries.

For the sake of simplicity, I do:
```
sudo apt-get install build-essential autoconf automake libboost-all-dev
```
That get's me everything I need when I start with a clean linux installation.

# Compilation and Installation
With the dependencies in place all you'll have to do from the directory in which you cloned the source is:
```
./autogen.sh
./confiugre
./make
./sudo make install
```

# Linking to the library
On my system, the library is installed into the **/usr/local/lib** directory. I like to create a symbolic link here, to the installed library, that will allow me to ignore the version specifics in the make files of my various applications.
```
cd /usr/local/lib
sudo ln -s libkisscpp-0.5.so.1.0.0 libkisscpp.so
```
i.e. That means my g++ commands only need **-lkisscpp** as apposed to **-lkisscpp-0.5** in order to facilitate linking to the library.

Your applications will also need to link to the C++ boost libraries, so keep that in mind when creating your make files.

# Configuration
A detailed description of KISSCPP configuration files can be found [here](https://github.com/TheLastCylon/kisscpp/wiki/Configuration-and-configuration-files.)

The short version of that is:

You need to define a place for your KISSCPP applications to:
1. find configuration files.
1. write log files.
1. write queue files.
1. write lock files.

To facilitate this, KISSCPP makes use of environment variables, they are:
1. KCPP_CFG_ROOT to specify the root directory for configuration files.
1. KCPP_LOG_ROOT to specify the root directory for log files.
1. KCPP_QUE_ROOT to specify the root directory for queue files.
1. KCPP_LOCK_DIR to specify the location for keeping application lock files.

For development use I edit **.bashrc** to export values for these environment variables.
```
export KCPP_LOCK_DIR=$HOME/lock
export KCPP_LOG_ROOT=$HOME/logs
export KCPP_CFG_ROOT=$HOME/conf
export KCPP_QUE_ROOT=$HOME/cache
```
In a live environment, I try to get the Sys. Admin to allow me to have a root to work from. Your environment and Sys. Admin will have to be involved in decisions regarding where these directories will be.

# Your applications
With all the above done, you now need to create a director, matching your application's id, within the directory indicated by **KCPP_CFG_ROOT**, and the place your application's configuration file in that directory.

For example:

Assume the application id is **foo**

Create a file in **$KCPP_CFG_ROOT/foo** named **foo.common.kcppcfg** and edit it to reflect your application's configuration.

Here's an example of the bare minimum configuration file:
```
{
  "kcc-server" : {
    "address"        : "0.0.0.0",
    "port"           : "9000"
  }
}
```
With that done, you should have the basics needed for running your **foo** application.

Again, for more detail on configuring your application, look at the wiki page "[Configuration and configuration files.](https://github.com/TheLastCylon/kisscpp/wiki/Configuration-and-configuration-files.)"