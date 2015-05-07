## System Requirements
You need the following packages to be installed on your computer:
- make
- git
- cmake
- g++

On Ubuntu/Debian you can install those packages with:
````sh
sudo apt-get install build-essential make git cmake
````

Recommended packages:
- doxygen
- qtcreator

## IDE
The core developers are currently using QtCreator. It qualifies as a good C++ IDE due to syntax highlighting, CMake integration and Autocompletion.

If you like CodeBlocks more then you can use it as well.

For the hardcore guys: Use vim or emacs ;)

### Setup for QtCreator
- Open QtCreator
- Open Project
- Select root CMakeLists.txt
- Select build folder
- Start hacking :) 

### Setup for VisualStudio
- Create build folder inside your source folder
- Execute cmake .. -G "Visual Studio 14 2015" or something similar there
- Open thhe created *.sln file inside the build folder with Visual Studio