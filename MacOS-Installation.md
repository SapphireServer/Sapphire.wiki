## Installing Sapphire on MacOS

You will need a development environment and at least OS X El Capitan (macOS High Sierra recommended) to build Sapphire. To setup your environment, Homebrew is recommended and this document will assume you're using it. To get started, see the [Homebrew documentation](https://docs.brew.sh), which also includes how to setup XCode Command Line Tools which you'll need for compilation.

### Setup Dependencies

```shell
brew install boost@1.65 cmake git mysql zlib
```

### Clone the Source

```shell
git clone https://github.com/SapphireMordred/Sapphire.git sapphire
cd sapphire
git submodule init
```

### Compile

```shell
mkdir build && cd build
cmake .. -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DBOOST_ROOT=/usr/local/Cellar/boost@1.65/1.65.0
make -j 4
```

### Configure

The build will output the binaries into `bin/` in the top level folder, along with a subdirectory for config files. You will need the game data files plus a running DB to point the binaries at.

```shell
# configure MySQL, skip this if it's already running
mysql.server start
mysql_secure_installation
mysql.server stop

# start it as a service
brew services start mysql
```

You can then run the servers as normal processes.