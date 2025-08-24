If you'd like to compile your own build of Cockatrice instead of using a pre-built version hosted on a 3rd party site, check out the guide below. 

- [Windows](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-windows)<br>
  - [Visual Studio Express 2013 using Qt5](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-with-visual-studio-express-2013-using-qt5)
  - [Visual C++ 2010 using Qt5 (*Win XP* and newer)](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-with-visual-c-2010-using-qt5)
  - [Connecting and Configuring Mysql (for use with servatrice)](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#connecting-and-configuring-mysql-for-use-with-servatrice)

- [Mac](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-os-x)
  - [with Homebrew](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-with-homebrew)
  - [with Macports](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-with-macports)

- [Linux](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-linux)
  - [Ubuntu](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu)
  - [Arch Linux](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#arch-linux)
  - [Fedora / CentOS](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#fedora--centos-linux)
 - [Debian](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#debian-linux)
 - [Gentoo](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#gentoo-linux)


***


## On Windows

#### Compiling with Visual Studio Express 2013 using Qt5
Visual Studio 2013 is supported on *Windows 7 SP1* and onwards. How ever once you have compiled the cockatrice client, the cockatrice installer and application can be run from a WindowsXP/Vista machine.

To build Cockatrice, we need the Cockatrice source code, its dependencies and build
tools. Everything is freely available. 

**Prerequisites**

01. [Visual Studio Express 2013  (Windows Desktop)](https://go.microsoft.com/?linkid=9832280)
02. [Qt libraries](http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe)
03. [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.2-win32-x86.exe) (Choose to add CMake to the System path for all users.)
04. [GitHub for Windows](https://github-windows.s3.amazonaws.com/GitHubSetup.exe)
05. [Nullsoft Scriptable Install System ](http://prdownloads.sourceforge.net/nsis/nsis-3.0b1-setup.exe?download)
06. [GnuWin zLib](http://gnuwin32.sourceforge.net/downlinks/zlib.php)

    > There's an known bug in the gnuwin32's zlib package.<br>(http://sourceforge.net/p/gnuwin32/bugs/169/)<br>To resolve edit c:\program files (x86)\GnuWin32\include\zconf.h with admin rights.<br>At line #287 and change `#if 1` to `#ifdef HAVE_UNISTD_H`

07. [OpenSSL for Windows](http://slproweb.com/products/Win32OpenSSL.html)
08. [MySQL Database Server](http://dev.mysql.com/downloads/mysql/) (only needed for servatrice, install x86 **NOT** x64)

**Compile from source**

As protobuf does neither provide an installer nor the libraries needed for Cockatrice, you have to build those with Visual Studio from the protobuf sources. 

Compile protobuf:

1. Open the GitHub Shell (Start &rarr; All Programs &rarr; GitHub, Inc &rarr; Git Shell )
2. Execute the following commands from inside the shell window:
```
git clone https://github.com/google/protobuf c:\protobuf
mkdir c:\protobuf\cmake\build
cd c:\protobuf\cmake\build
cmd.exe /C "cmake -G ""Visual Studio 12 2013"" -DBUILD_TESTING=OFF .."
msbuild c:\protobuf\cmake\build\protobuf.sln /p:Configuration=Release /p:PlatformToolset=v120_xp
```

Compile Cockatrice:

1. Open the GitHub Shell (Start &rarr; All Programs &rarr; GitHub, Inc &rarr; Git Shell )
2. Execute the following commands from inside the shell window:
```
git clone https://github.com/Cockatrice/Cockatrice c:\Cockatrice
mkdir c:\Cockatrice\build
cd c:\Cockatrice\build
cmd.exe /C "cmake -DWITH_SERVER=1 -DCMAKE_PREFIX_PATH=""C:\Qt\5.5\msvc2013\lib\cmake;C:\protobuf\src;C:\protobuf\cmake\build\Release"" .."
msbuild C:\Cockatrice\build\PACKAGE.vcxproj /p:Configuration=Release /p:PlatformToolset=v120_xp
```

If all goes well, the installer for the Cockatrice client will be located in the build directory with the naming convention of Cockatrice_win32_git-{buildnumber}_{builddate}.exe .

#### Connecting and Configuring MySQL (for use with servatrice)
> Due to a known bug (https://github.com/Cockatrice/Cockatrice/issues/865) please verify that you disable "STRICT_TRANS_TABLES" in you mysql configuration.This step is outlined below for windows users but the settings is the same for linux based users as well.  The only difference is the location of the mysql ini configuration file.  Linux users should refer to there particular distro for file location specific information.

First you will need to copy the mysql libraries that are included with the installer into the windows directory.

1. Open PowerShell as Administrator (Start &rarr; All Programs &rarr; Accessories &rarr; Windows Powershell &rarr; {press and hold the left shift key while right clicking your mouse button hovering over} Windows Powershell &rarr; From the popup menu select "Run as administrator"
2. Execute the following commands from inside the shell window:
```
copy "$env:ProgramFiles (x86)\MySQL\MySQL Server 5.6\lib\libmysql.dll" "$env:windir\"
```
3. Close the PowerShell window.
4. Open a Windows Explorer Window (Start &rarr; All Programs &rarr; Accessories &rarr; Windows Explorer)
5. Edit the %PROGRAMDATA%\MySQL\MySQL Server 5.6\my.ini file and remove the "STRICT_TRANS_TABLES" text from the sql-mode line.
```
The line should look like this: sql-mode="NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"
```
After the change is made, restart your PC.
Finally, edit your servatrice.ini and setup the [database] section accordingly.

*Note*:  If you do not want to pass the "--config" option through command line to start servatrice, the servatrice.ini configuration file will need to be placed in the %LOCALAPPDATA%\Cockatrice\Servatrice\ folder.



___

####Compiling with Visual C++ 2010 using Qt5

(Qt5 is supported from *Windows XP* onwards, look into Qt4 otherwise)

To build Cockatrice, we need the Cockatrice source code, its dependencies and build
tools of course. Everything is freely available. 

**Prerequisites**

01. [Microsoft Windows SDK for Windows 7](http://www.microsoft.com/en-us/download/details.aspx?id=8279)
02. [Visual C++ 2010 SP 1 Compiler Update for Windows SDK 7.1](http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=4422)
03. [Microsoft Visual C++ 2010 Express](http://go.microsoft.com/?linkid=9709949)
04. [Microsoft Visual Studio 2010 Service Pack 1](http://www.microsoft.com/en-us/download/details.aspx?id=23691)
05. [Qt libraries](http://download.qt.io/official_releases/qt/5.4/5.4.1/qt-opensource-windows-x86-msvc2010_opengl-5.4.1.exe)
06. [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.2-win32-x86.exe)
07. [Git](http://git-scm.com/download/win)
08. [Protobuf](https://github.com/google/protobuf/archive/master.zip)
09. [Nullsoft Scriptable Install System](http://nsis.sourceforge.net/Download)
10. [GnuWin zLib](http://gnuwin32.sourceforge.net/downlinks/zlib.php)
11. [MySQL Database Server (only needed for servatrice)](http://dev.mysql.com/downloads/mysql/)

**Installation of the Prerequisites**

Problems will occur if you don’t install the first four steps (all the Microsoft SDK and Visual Studio packages) in the exact order listed here.

1. Install Microsoft Windows SDK for Windows 7.
2. Apply the Visual C++ 2010 SP 1 Compiler Update for Windows SDK 7.1
3. Install Visual C++ 2010 Express (Start the web installer, you may disable Silverlight)
4. Apply Visual C++ 2010 Express Service Pack 1
5. Install Qt libraries.
6. Install NSIS.
7. Install cmake. (Choose to add CMake to the System path.)
8. Install git. (Choose Run Git from Windows Command Prompt.)
9. Install GnuWin zLib
10. Install MySQL Database Server (only needed for servatrice, install x86 **NOT** x64)
 
**Compile from source**

As protobuf does neither provide an installer nor the libraries needed for Cockatrice, you have to build
those with Visual Studio from the protobuf sources. 

Begin by downloading the cockatrice source.

1. Right click into a folder, select Git Gui, then Clone Existing Directory
2. Enter Source Location https://github.com/Cockatrice/Cockatrice
3. Enter target directory (from now on called Cockatrice), click clone and wait until the sources have been downloaded
4. Close Git Gui.


Now prepare protobuf:

1. Create a build directory inside the Cockatrice directory.
2. Copy the protobuf-master.zip into the build directory.
3. Right click the zip, choose Extract all. (This uses the Windows included zip unpacker to extract the archive.) To be clear: you will have a Cockatrice/build/protobuf-master/protobuf-master directory hierarchy after that!

Build protobuf dependencies for Cockatrice:

1. Start Visual C++ 2010 Express and from the File menu Open Project/Solution, move to the
Cockatrice/build/protobuf-master/protobuf-master/vsprojects directory and choose protobuf.sln.
2. Navigate throught the Conversion Wizard, you don’t need to create a backup.
3. After the conversion is finished, open the projects (uncheck “Ask me for every project in this
solution” and click OK).
4. You don’t need to look at the conversion report.
5. Select Release or Debug in the toolbar. Release optimizes the code for size and speed, while
Debug creates larger, slower binaries, used for development. You need to use the same setting for
Cockatrice later! We suggest to use Release.
6. Right click on libprotobuf, choose Build. Note that the output should say: Build started: Project
libprotobuf, Configuration: Release Win32
7. Then right click on protoc, choose Build. This will build libprotoc and the protoc executable, also as
Release Win32.
8. After the build succeeded, close Visual C++.

The Cockatrice/build/protobuf-master/protobuf-master/vsprojects/Release directory now contains libprotobuf.
dll, libprotobuf.lib and protoc.exe which are needed for Cockatrice.

Now everything is ready to compile Cockatrice.

1. Start CMake GUI, locate the Cockatrice directory and locate the Cockatrice/build directory. Then click Configure and choose Visual Studio 10 2010. An error will occur during the Configure process because CMake does not know the location of a number of the dependencies.
2. Locate the Qt5Widgets cmake option and double click the value field allowing you to change its location. Locate the path the Qt5Widgets were installed in.

 > Typically this is located in the directory (C:/Qt/Qt5.3.2/5.3/msvc2010_opengl/lib/cmake/Qt5Widgets)
3. Once the Qt5Widgets value is defined, click configure button once again.  Another error will occur in the configure process.  Repeat the same steps as describe in #2 & #3 till all the following Qt dependency requirements are met.

 > Qt5Concurrent,Qt5Core,Qt5Gui,Qt5LinguistTools,Qt5Multimedia,Qt5Network,Qt5PrintSupport,Qt5Svg,Qt5Xml
4. Locate the QT_QMAKE_EXECUTABLE option and locate the qmake.exe file.  

 > Typically this is located in C:/Qt/Qt5.3.1/5.3/msvc2010_opengl/bin/qmake.exe
5. Locate and define the protobuf cmake requirements, to do so check Advanced, enter “protobuf” in the Search field,

    * Set PROTOBUF_INCLUDE_DIR to Cockatrice/build/protobuf-master/protobuf-master/src/
    * Set PROTOBUF_LIBRARY to Cockatrice/build/protobuf-master/protobuf-master/vsprojects/Release/libprotobuf.lib
    * Set PROTOBUF_PROTOC_EXECUTABLE to Cockatrice/build/protobuf-master/protobuf-master/vsprojects/Release/protoc.exe
    * Set PROTOBUF_PROTOC_LIBRARY to Cockatrice/build/protobuf-master/protobuf-master/vsprojects/Release/libprotoc.lib

6. Enter “zlib” in the Search field.

    + Set ZLIIB_INCLUDE_DIR to C:/Program Files (x86)/GnuWin32/include
    + Set ZLIB_LIBRARY to C:/Program Files (x86)/GnuWin32/lib/zlib.lib

    > There's an known bug in the gnuwin32's zlib package. (http://sourceforge.net/p/gnuwin32/bugs/169/) To resolve edit c:\program files (x86)\GnuWin32\include\zconf.h with admin rights at line #287 and<br>
change `#if 1` to `#ifdef HAVE_UNISTD_H`
 
7. If you want to compile the servatrice (server) component, locate the WITH_SERVER option and check the checkbox located in the value field.

    > If you choose to compile the server you will also need to configure the dependency path for the Qt5Sql component by following steps 2 and locating the appropriate folder path. 

8. Click Generate, then close CMake GUI. The project files have been generated.

    > **Pro Tip**: Once the required cmake files are generated there is a file named CMakeCache.txt file located in the build directory that contains all the settings you just defined.  If you plan on compiling again at a later date and don't want to constantly locate the required dependency paths, copy this file out some were and put it back in the root of the build directory during your next compile time and when you open cmake it will pull in all the settings from the cache file.

9. Start Visual C++ 2010 Express and from the File menu select Open Project/Solution, point to the
Cockatrice/build directory and choose Cockatrice.sln.
10. Select Release or Debug in the toolbar exactly as you did for protobuf. We suggest Release.
11. Right click on PACKAGE, choose Build.

If all goes well, the installer for the Cockatrice client will be located in the build directory with the naming convention of Cockatrice_win32_git-{buildnumber}.exe .

#### Connecting and Configuring MySQL (for use with servatrice)
First you will need to copy the mysql libraries that are included with the installer into the windows directory.
Copy the file libmysql.dll from the {MySQL-Install-Diretory}\lib directory to C:\Windows

    Default install path for MySQL [ %ProgramFiles(x86)%\MySQL\MySQL Server 5.6\ ]

Next you will need to set the sql mode.  Edit the my.ini file and remove the "STRICT_TRANS_TABLES" text from the sql-mode line.

    my.ini file can be found in [ %PROGRAMDATA%\MySQL\MySQL Server 5.6\ ] 
    The line should look like this: sql-mode="NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"

After the change is made, restart your PC.

Finally, edit your servatrice.ini and setup the [database] section accordingly.

*Note*:  If you do not want to pass the "--config" option through command line to start servatrice, the servatrice.ini configuration file will need to be placed in the %LOCALAPPDATA%\Cockatrice\Servatrice\ folder.

___

## On OS X
You can compile cockatrice manually following the instructions in the [README](https://github.com/Daenyth/Cockatrice/blob/master/README.md) after installing the dependencies.

#### Compiling with Homebrew
Cockatrice is available through Homebrew: `brew install homebrew/games/cockatrice`

#### Compiling with Macports
Macports has an unofficially-submitted cockatrice portfile in the native tree, and you can simply `sudo port install cockatrice`. Any issues should be directed to the macports maintainer before being raised here.

Note: For troubleshooting failed port installs due to Qt4 on OSX 10.6, check [#132](https://github.com/Cockatrice/Cockatrice/issues/132)

For manual compiling, install dependencies `sudo port install qt4-mac protobuf-cpp cmake`.

For servatrice, you also need to install `libgcrypt`.

## On Linux
[Ubuntu](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu) | [Arch](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#arch-linux) | [Fedora/CentOS](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#fedora--centos-linux) | [Debian](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#debian-linux) | [Gentoo](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#gentoo-linux) 

### Ubuntu
You can compile cockatrice manually following the instructions in the [README](https://github.com/Daenyth/Cockatrice/blob/master/README.md) after installing the dependencies.

Install dependencies for the Qt4 version with `sudo apt-get install build-essential g++ qtmobility-dev libprotobuf-dev protobuf-compiler libqt4-dev`

On Ubuntu precise you will need a PPA for the Qt5 and cmake packages, `sudo add-apt-repository ppa:ubuntu-sdk-team/ppa && apt-get update`.

The dependencies for Qt5 on ubuntu can be downloaded from the [QT source page found here](http://www.qt.io/download-open-source/). You'll need to use the `-DCMAKE_PREFIX_PATH=` flag on cmake to specify where you installed Qt5 ([More info can be found here](http://doc.qt.io/qt-5/linux-building.html)).
You need cmake >= 2.8.9 in order to compile with Qt5.

Note: You'll need to make sure you have both `libqt5multimedia5` and `libqt5multimedia5-plugins` installed in order to enable sound.

To run servatrice with a database you will also need to install `libqt5sql5-mysql`

### Arch Linux
Cockatrice is available compiled with Qt5 in the AUR as [cockatrice-git](https://aur.archlinux.org/packages/cockatrice-git/)

### Fedora / CentOS Linux
Start by installing the EPEL repository requirements

CentOS 6:
```
cd ~
sudo yum -y groupinstall "development tools"
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/${PROCARC}/epel-release-6-8.noarch.rpm
```
> Where $PROCARC is either x86 (for 32bit) or x86_64 (for 64bit)

CentOS 7 with Qt5:
```
cd ~
sudo yum -y groupinstall "development tools"
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/7/${PROCARC}/e/epel-release-7-5.noarch.rpm
```

> Where $PROCARC is either x86 (for 32bit) or x86_64 (for 64bit)

Next Install the dependencies

CentOS 6 :
```
sudo yum -y install wget qt5* cmake28 libgcrypt-devel
```

CentOS 7 :
```
sudo yum -y install wget qt5* cmake libgcrypt-devel
```

Fedora 21:
```
sudo yum -y groupinstall "development tools"
sudo yum -y install wget qt5* c-development cmake libgcrypt-devel dh-autoreconf
```

Fedora 22:
```
sudo /usr/bin/dnf -y groupinstall "development tools"
sudo /usr/bin/dnf -y install wget qt5* cmake libgcrypt-devel dh-autoreconf gcc-c++
```


Download protobuf and compile

```
cd ~
git clone https://github.com/google/protobuf
cd protobuf
./autogen.sh
./configure
make
```
Install the protobuf components

`sudo make install`

Configure your linked libraries to locate protobuf

```
sudo echo "/usr/local/lib" >> /etc/ld.so.conf
sudo ldconfig
```

Download the Cockatrice source and compile

```
cd ~
git clone https://github.com/Cockatrice/Cockatrice
cd Cockatrice
mkdir build
cd build
cmake28 ..
make
```
> On Fedora and CentOS 7, replace "cmake28 .." line above with "cmake .."


> If you would like to install the server along with the client replace the "cmake28 .." line above with "cmake28 -DWITH_SERVER=1 .."

Install the client/server components

`sudo make install`

The client will install to the /usr/local/bin/ folder. 
Icons for the client *should* be created in your Gnome Menu as well.

### Debian Linux
(lines starting with '#' must be executed as root, while the ones starting with '$' can be executed as normal users)
```
# apt-get install qt-sdk build-essential qt4-dev-tools qtmobility-dev libprotobuf-dev protobuf-compiler libqtmultimediakit1 cmake git 
$ cd
$ git clone git://github.com/Cockatrice/Cockatrice
$ cd Cockatrice
$ mkdir build
$ cd build
$ cmake ..
$ make
# make install
```

### Gentoo Linux
Emerge qt-meta and libprotobuf and you should be ready to compile
```
sudo emerge -av qt-meta libprotobuf
```
Then clone Cockatrice
```
git clone git://github.com/Cockatrice/Cockatrice && cd Cockatrice
```
Afterwards, you can create a build directory and cmake inside it
```
mkdir build && cd build
cmake [OPTIONS] ../
```
`[OPTIONS]` being:

 * `-DWITH_SERVER=1` Build the server
 * `-DWITH_CLIENT=0` Do not build the client
 * `-DWITH_ORACLE=0` Do not build Oracle
 * `-DWITH_QT4=1` Force compilation to use Qt4 instead of Qt5.
 * `-DCMAKE_BUILD_TYPE=Debug` Compile in debug mode. Enables extra logging output, debug symbols, and much more verbose compiler warnings.
 * `-DUPDATE_TRANSLATIONS=1` Configure `make` to update the translation .ts files for new strings in the source code. Note: Running `make clean` will remove the .ts files.

It is recommended to use `-DWITH_QT4=1` because the package qt-meta installs qt4.

When cmake finishes, it's all downhill from there:
```
make && make install
```
OPTIONAL: To speed up compiling use:
```
make -j[N]
```
`[N]` being the amount of CPU's + 1 or whatever number you set in your `make.conf` under the `MAKEOPTS` flag.