## Installing Sapphire on Linux

This document expects you to have a development environment for Linux setup.

1. [Setup](#setup)
2. [Download](#download)
3. [Build](#build)
4. [Configure](#configure)


## Setup

You will need to install build and runtime dependencies before compiling, please see below for your specific distribution.

- [CentOS/RHEL/Fedora](#centosrhelfedora)
- [Debian/Ubuntu](#debianubuntu)
- [Archlinux](#archlinux)


### CentOS/RHEL/Fedora

If you don't already have a development environment setup, run the following:
```shell
yum groupinstall -y development
```

Install development headers and tools:
```shell
yum install -y cmake git libmysqlclient-devel zlib-devel
```

After installing all dependencies, you can proceed to [download](#download), [build](#build), and [configure](#configure).

Care must be taken when considering versioning for libraries (such as Boost), especially in rolling release distros such as Arch Linux, in which you must take extra steps to make sure you're targeting the correct version.

### Debian/Ubuntu

If you don't already have a development environment setup, run the following:
```shell
apt install -y build-essential
```

Install development headers and tools:
```shell
apt install cmake git libmysqlclient-dev zlib1g-dev
```

After installing all dependencies, you can proceed to [download](#download), [build](#build), and [configure](#configure).


### Archlinux

If you don't already have a development environment setup, run the following:
```shell
pacman -Sy --needed base-devel
```

Install development headers and tools:
```shell
pacman -Sy cmake git libmariadbclient
```

After installing all dependencies, you can proceed to [download](#download), [build](#build), and [configure](#configure).


## Download

```shell
git clone --recursive https://github.com/SapphireMordred/Sapphire.git sapphire

#required for current client version. Otherwise checkout the appropriate version for your client
git checkout develop 
```


## Build

```shell
mkdir build && cd build
cmake ..
make -j 4
```


## Configure

The build will output the binaries into `bin/` in the folder you invoke cmake from, along with a nested subdirectory for config files. You will need the game data files plus a running MySQL DB to point the binaries at. You can then run the servers as normal processes.