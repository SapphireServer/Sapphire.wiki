## Installing Sapphire on Linux

This document expects you to have a development environment for Linux setup. If that's not the case, you can get the basics with one of the following.

CentOS/RHEL/Fedora
```shell
yum groupinstall -y development
```

Debian/Ubuntu
```shell
apt install -y build-essential
```
Archlinux
```shell
pacman -Sy --needed base-devel
```

### Setup Dependencies

CentOS/RHEL/Fedora
```shell
yum install -y boost-devel cmake git libmysqlclient-devel zlib-devel
```

Debian/Ubuntu
```shell
apt install cmake git libboost-dev libmysqlclient-dev zlib1g-dev
```

Archlinux
```shell
pacman -Sy boost-libs cmake git libmariadbclient
```

### Clone the Source

```shell
git clone --recursive https://github.com/SapphireMordred/Sapphire.git sapphire
```

### Compile

```shell
mkdir build && cd build
cmake ..
make -j 4
```

### Configure

The build will output the binaries into `bin/` in the top level folder, along with a subdirectory for config files. You will need the game data files plus a running MySQL DB to point the binaries at. You can then run the servers as normal processes.