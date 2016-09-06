# Compiling for Windows

Requirements:

* Windows Installer XML Toolset 3.5 http://wixtoolset.org/releases/v3.5/stable
* MinGW http://mingw.org/ (`C:\MinGW\bin` will likely need to be added to the system environment PATH variable)

# Compiling for Linux (Ubuntu)

The following packages need to be installed:

`sudo apt-get install build-essential`

`sudo apt-get install libreadline-dev wx3.0-headers libwxgtk3.0-0v5 libwxgtk3.0-dev`

Then, simply run: `make`

The command-line executable in `bin/bossac` is the tool we are using.