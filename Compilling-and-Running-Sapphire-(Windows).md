## **MAKE SURE YOU HAVE THE DEPENDENCIES LISTED ON THE README FIRST**

1. Clone the Sapphire project using Git, by doing `git clone https://github.com/SapphireMordred/Sapphire` on the folder you want Sappphire in. It'll already be cloned into a folder called `Sapphire`, so no need to make one. Alternatively, you can download a ZIP file of the master branch - **but this is not recommended.** You can learn how to use git [here](https://git-scm.com/documentation) (official git documentation) or [here](https://gist.github.com/blackfalcon/8428401) (guide written by a user).

2. You'll need CMake for the next step. Generally, Visual Studio comes with it built in and simply opening the project folder. However, since that wasn't working for me - I'm writing the "manual" way to do this. You can get CMake [here (32-bits)](https://cmake.org/files/v3.10/cmake-3.10.0-win32-x86.msi) or [here (64-bits)](https://cmake.org/files/v3.10/cmake-3.10.0-win64-x64.msi).

3. **(IF YOU'RE USING VS2017 YOU CAN GO TO STEP 4 INSTEAD) If you simply followed the CMake setup, you should have it on your PATH environment variables. That simply means that you don't have to navigate to the CMake folder to use it. Open a commandline, and simply type `cmake -DCMAKE_BUILD_TYPE="Debug" && cmake --build .` - And that should build a Visual Studio solution to *actually* compile the server. To do this using the Visual Studio CMake, however, you should do it like so:

4. **(ALTERNATE STEP TO 3)** Open the project via `File` > `Open` > `Folder` and wait, till CMake automatically finishes cache generation. Right click any CMakeLists.txt and select build to build a application. To configure debug startup parameters, select `Debug and Launch settings`, the application you want to set up parameters for, and add a `args` json array containing your launch parameters in `configurations`. If Visual Studio fails to generate a CMake Cache or does not show options to build, make sure that the newest version of it is installed and all environment variables are set correctly. Keep in mind that generating a cache can take a while on some machines.

The solution `Sapphire.sln` is generated in the main Sapphire folder.

5. Now, you can simply double click the `Sapphire.sln` file, or, on Visual Studio (2017), `File` > `Open` > `Project/Solution` (Or press `CTRL+SHIFT+O`)

6. To build the project, simply go to `Build` > `Build Solution`, or press `CTRL+SHIFT+B`. Now, the project is compiled and almost ready for use.

7. Now you will need to configure your MySQL server and import the files provided inside the `sql` folder. There's two ways of doing this: You can use git bash and use the `sql_import.sh` file, and for that you might need to edit it to insert the correct password. Unless, you set no password when setting MySQL up. If so, simply running it should import the needed SQL files. The other way, is using HeidiSQL (which you can download [here](https://www.heidisql.com/download.php)) and, simply connecting to your MySQL server with your username and password, and mass importing the files located inside the `sql`folder.

8. Now you should simply set-up the `xml`files inside the `bin/config` folder. Especifically, `settings_lobby.xml`, `settings_rest.xml`, `settings_zone.xml`.

The parts you'll need to edit are the `DataPath` and `MySql` tags, to point it towards your game files on all three files, and your user/password and database for Sapphire on the MySQL server. For example, that path on my computer is like this: `E:\\SquareEnix\\FINAL FANTASY XIV - A Realm Reborn\\game\\sqpack\\ffxiv` - **You do need the double dashes to make it function properly.**

The next one, is the `MySQL` tags. By default, they'll look like this, more or less -
```xml
<Mysql>
 <Host>127.0.0.1</Host>
 <Port>3306</Port>
 <Username>root</Username>
 <Pass></Pass>
 <Database>sapphire</Database>
</Mysql>
```

If you haven't added a password to your MySQL setup and simply made a database called `sapphire`, the default should be good to go. However, if you did add a password, you simply need to put it between the `Pass` tags. So, for example: `<Pass>password</Pass>`. The other thing to take note of, is the `Database` tag. If it's named anything else, you simply need to edit `sapphire` to the name of your database on all three files.

9. Now, that's basically it. You simply need to run the `server_lobby.exe`, `server_rest.exe` and `server_rest.exe` and the server should simply start up. You can read about GM commands and Sapphire's debug commands over here on the wiki. You'll also need a launcher to connect to the server, which we provide one, [here](https://github.com/SapphireMordred/SapphireLauncher). Compilling it is simple, but there's still a small guide on the README.