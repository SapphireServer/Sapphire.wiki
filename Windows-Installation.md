## Installing Sapphire on Windows 

**MAKE SURE YOU HAVE THE DEPENDENCIES LISTED ON THE README FIRST**

1. [Windows Linux Subsystem](#windows-linux-subsystem)
2. [Prerequisites](#prerequisites)
3. [Obtaining the Source](#obtaining-the-source)
   - [Git Command Line](#git-command-line)
   - [Visual Git client](#visual-git-client)
4. [Setup Development Environment](#setup-development-environment)
5. [Build the Project](#build-the-project)
6. [Build the Launcher](#build-the-launcher)
7. [Configuration](#configuration)
   1. [Configure Sapphire Servers](#configure-sapphire-servers)
   2. [Import the Database](#import-the-database)
      - [Bash CLI](#bash-cli)
      - [GUI Client](#gui-client)
8. [Running the Server](#running-the-server)
   - [Connecting to a Server](#connecting-to-a-server)

### Windows Linux Subsystem

If you're not sure what this is, you can [skip this section](#prerequisites) and continue onto the general Windows installation guide, otherwise keep reading.

Sapphire will also operate correctly (save for unforeseen issues) within the Windows Linux Subsystem (WSL) and is actively tested in this environment. While setup will not covered in this guide, please note that it does work and you may prefer to use this environment for development over the standard Windows development environment.

As a note for people using the Ubuntu WSL environment, Boost 1.63 is not in the standard repo on Ubuntu 14.04 LTSB and you need to either build it yourself, use a backports ppa or change your release stream from LTSB and update your Ubuntu install to a more recent version for easy access to prebuilt boost libraries of more recent Boost versions.

### Prerequisites

- [Visual Studio 2017](https://www.visualstudio.com/downloads/)
- [MySQL Server](https://dev.mysql.com/downloads/mysql/) 5.6 or later
- [Boost](http://www.boost.org) version 1.65.0 MSVC 14.1
- MySQL client (optional) ex: [HeidiSQL](https://www.heidisql.com/download.php)
- [Git](https://git-scm.com/download/win) or a graphical Git client like [GitKracken](https://www.gitkraken.com)

Installation of these will be explained later in the guide.


### Obtaining the Source
#### Git command line

1. Open git bash and navigate to a directory of choice

2. Clone the Sapphire source, including submodules
   ```sh
   git clone --recursive https://github.com/SapphireMordred/Sapphire.git
   ```
   2a. To update the main Sapphire  source, open a git bash shell from inside the Sapphire source directory and run the following

   ```sh
   git pull
   git submodule update --init --recursive
   ```
   ![Git commands for Sapphire](https://i.imgur.com/f9VQvHz.png)

3. Clone the Sapphire Launcher source

  ```sh
  git clone https://github.com/SapphireMordred/SapphireLauncher.git
  ```
  ![Sapphire launcher](https://i.imgur.com/GidIjeM.png)


#### Visual Git client

Using [GitKracken](https://www.gitkraken.com) as example:

1. Open GitKracken, and select to clone new repository from https://github.com/SapphireMordred/Sapphire.git and choose a folder to save the files.

   ![GitKracken1](https://i.imgur.com/ook3SMi.png)

2. Choose "yes" to initialize submodules.

   2a. To update the source, you can visually click on a newer commit or use the git pull button. To update the submodules, right click on the submodule and choose the "update" option.

   ![GitKracken2](https://i.imgur.com/zjNmCT6.png)

3. Clone the Sapphire Launcher repository from https://github.com/SapphireMordred/SapphireLauncher.git

### Setup Development Environment
#### Installing Visual Studio 2017 with C++ and C# support

1. Download the Visual Studio 2017 installer and open it. (The community edition is fine!)

   ![VS2017 download](https://i.imgur.com/ES38HzD.png)
2. Run the installer selecting the .Net Desktop development and Desktop development with C++ options.

   ![VS2017 Install 1](https://i.imgur.com/MPxTVnW.png)
3. Switch to Individual components. You'll need to also select NuGet for installation. Select any additional features as needed. You can always add them later.

   ![VS2017 Install 2](https://i.imgur.com/RzKVFe7.png)
4. Wait for the installation to complete. You will be prompted to restart your computer.

#### Install the Boost C++ library and compilers

1. Download [Boost for Windows](https://dl.bintray.com/boostorg/release/1.65.0/binaries/boost_1_65_0-msvc-14.0-32.exe).
    1. Sapphire on Windows requires Boost 1.65.0 at this time
    2. Compiling on Windows requires the MSVC 14.1 binaries.
    3. 32 bit is recommended at this time as the included zlib/libmysql only supports 32bit builds of Sapphire.

2. Install Boost. This step may take a while as there are many files.

3. Add Boost to your Windows Environment Variables. 

   You can access this from the System Control Panel, and then clicking on Advanced System Settings.

   ![CP](https://i.imgur.com/i4pS75r.png)

   Then add the entries for Boost. You may need to restart your computer for this to take effect.

   ![Env Vars](https://i.imgur.com/fBkZn7g.png)

   #### (Optional: Install CMake)

   1. TODO

   #### Install MySQL Server

   1. [Download MySQL Community Server 5.7](https://dev.mysql.com/downloads/mysql/) or later.

      1a. You can use premade setups like those found in WAMP, XAMPP, or others.

   2. Install MySQL Server and make note of the password you set. 

      2a. You can set up additional users later.

   ​
### Build the Project

1. Open Visual Studio 2017

2. Using the "Open Folder" file option, browse to the Sapphire source code folder. The project should open and CMake may begin generating a cache automatically. 

   2a. If you're using external CMake, open the generated SLN file instead.

3. If a CMake cache was not generated, open the CMakeSettings.json file in Visual Studio.

4. Edit the cmake generator fields from `Visual Studio 14 2015` to `Visual Studio 15 2017` and save the file. CMake will start generating a cache. This may take a few minutes depending on your computer.

   ![cmakesettings](https://i.imgur.com/ZF2ruPN.png)

   4a. You can regenerate the CMake cache from the CMake menu or by right-clicking the CMakeLists.txt file.

5. Build the solution. Depending on how your Visual Studio is configured, you can build by:
   `CMake` menu > `Build All`
   `Build` menu > `Build All`
   Right-click the CMakeLists.txt file and select `Build`

6. Files will be generated in the `Sapphire source folder`\bin

### Build the Launcher

1. Open the `Sapphire Launcher` source folder.
2. Open the `SapphireBootWPF.sln` solution file. It should open Visual Studio 2017.
3. Right-click the Solution and select `Restore NuGet Packages`. 

   ![Launcher Restore NuGet](https://i.imgur.com/riyn8FJ.png)
4. Set your build target. The defaults are `Debug` and `Win32` 
5. Build the launcher.
6. You can find the launcher executable files in `Sapphire launcher`\bin\[`x86`/`x64`]\\[`Debug`/`Release`] accordingly. 

## Configuration

### Configure Sapphire Servers

1. Open the `Sapphire source`\bin\config folder. 
2. Open each server's settings.xml file.
3. Adjust the **ListenIp**, **ZoneIp**, and **RestHost**  IP addresses if needed. For a local server for testing, keep these as `127.0.0.1`
4. Adjust the **DataPath**'s of the server's settings.xml, to your FFXIV installation's game\sqpack\folder. Double backslashes are required. This will need to be adjusted to `C:\\Program Files (x86)\\SquareEnix\\FINAL FANTASY XIV - A Realm Reborn\\game\\sqpack\\` if you have installed FFXIV to its default location.
5. Adjust the MySQL settings to match your MySQL server. 
   **Host** - the IP of the machine your MySQL server is running on. Default: `127.0.0.1`
   **Port** - the port that the MySQL server can be accessed on. Default: `3306`
   **Username** - the username for your MySQL server. Default: `root`
   **Pass** - the password for your MySQL server. Use the password you set during MySQL Server installation. If you used a pre-packaged MySQL server, the default root password may be blank or vary.
   **Database** - the database name for your Sapphire server. Default: `sapphire`
6. Each configuration file also has server-specific parameters. Do not adjust these unless you are familiar with them.

### Import the Database

#### Bash CLI
1. Go to the `Sapphire source\sql` folder.
   1. Edit `import.sh` to match your environment. These settings will assume you are running all servers on the same computer you're currently using. The command paths may need to be adjusted to your environment.
      IMPORT_PATH="`full path to your Sapphire source folder\\sql.`"
      **Note**: This path needs to use double forward slashes.
      **Ex**: `C://Users//[your username here]//Documents//Sapphire//sql//`
      USER=`your MySQL username`
      PASS=`your MySQL password (can be blank)`
      DBNAME=`your Sapphire database name`
   2. Run the `import.sh` file.

#### GUI Client

Using a graphical MySQL client such as HeidiSQL:

1. Download [HeidiSQL](https://www.heidisql.com/download.php). You can install it or use the Portable installation.
2. Run HeidiSQL and add a new server session. Adjust the settings to match your MySQL server. Then click Open.
   **Hostname / IP** - the hostname or IP of your server default: `127.0.0.1`
   **User** - the username for your MySQL server. Default: `root`
   **Password** - the password for your MySQL server. Use the password you set during MySQL Server installation. If you used a pre-packaged MySQL server, the default root password may be blank or vary.
   **Port** - the port that the MySQL server can be accessed on. Default: `3306`
3. Create a new database named `sapphire`. The default options are fine.
   Note: If you want to name your database something else, adjust the other config above.

   ![new db](https://i.imgur.com/Hh3wCkK.png)
4. Select the `sapphire` database so it is highlighted. Then go to `File` > `Run SQL File`

   ![run sql 1](https://i.imgur.com/j1OnP4U.png)
5. Navigate to your `Sapphire source\sql` folder and select all of the files. HeidiSQL will then run each file on the `sapphire` database.

   ![run sql 2](https://i.imgur.com/hvAKK9V.png)
6. Refresh HeidiSQL to verify the import was successful. You may need to run the update.sql file again if it contains any data.

   ![db import](https://i.imgur.com/ad1YLXe.png)

## Running the Server

1. Start your MySQL server if it is not running.
2. Start sapphire_lobby.exe
   Note: You may be prompted by Windows Firewall to allow access.
3. Start sapphire_api.exe
   Note: You may be prompted by Windows Firewall to allow access.
   Note 2: The REST server requires Port 80 to function. Ensure no other programs are using this port like Skype, Apache/httpd, etc.
4. Start sapphire_zone.exe
   Note: You may be prompted by Windows Firewall to allow access.

### Connecting to a Server

1. Open the Sapphire Launcher
   ![launcher 1](https://i.imgur.com/ustDL9W.png)

2. Click on the gear in the top right to enter the Launcher settings
   ![launcher 2](https://i.imgur.com/8KNAphi.png)

3. Enter the URL to connect to your REST server. Default: `http://localhost/login.html`
   Note: Press `Check availability` to confirm your URL works.
4. Navigate to your FFXIV installation and select the ffxiv.exe for DirectX9 mode or ffxiv_dx11.exe for DirectX11 mode.
   Note: the default path is `C:\Program Files (x86)\SquareEnix\FINAL FANTASY XIV - A Realm Reborn\game`
5. Select your Expansion level and Language.
6. You should be greeted by the Sapphire Login screen.

   ![launcher login](https://i.imgur.com/tjpZYZS.png)
7. Create an account if needed and login.