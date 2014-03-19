#### Compile MuPDF Source
Download MuPDF source from http://code.google.com/p/mupdf/downloads/list.
For example, mupdf-1.3-source.zip.

Then unzip it and place it in mupdf-qt source directory. Build it with gcc, mingw or VS!

_**Warning:**_ With mupdf-1.3-souce.zip, you should do some changes first.See http://git.ghostscript.com/?p=mupdf.git;a=commitdiff;h=a9c8633ee803201bac4907b9f633a56c32051675.

_**See Also:**_ [[Compile MuPDF in Windows with MSYS MinGW]]

#### Run CMake
Create a build directory and run CMake:

	mkdir build
	cd build
	cmake ..

_**Warning:**_ For Linux users, you should install freetype dev package first. For example, on Ubuntu:
``` sudo apt-get install libfreetype6-dev ```

_**Warning:**_ For Windows users, maybe you should add Qt(directory contains qmake.exe) to PATH.

_**Warning:**_ For Windows users using MSYS-MinGW, maybe you should try ```cmake -G "MSYS Makefile" ..``` or ```cmake -G "MinGW Makefiles" ..```.

_**Warning:**_ For Windows users, if you encounter error like:

	sh.exe was found in your PATH, here:
	C:/Program Files/Git/bin/sh.exe
	For MinGW make to work correctly sh.exe must NOT be in your path.
	Run cmake from a shell that does not have sh.exe in your PATH.	

delete cmake cache first and then rename C:/Program Files/Git/bin/sh.exe while run cmake again.

#### Run Make
Finally, run command:

	make

_**Warning:**_ For Windows users with VS, you don't need to do this. Just open mupdf-qt.sln and build.

_**Warning:**_ For Windows users using MSYS-MinGW, maybe you should try ```mingw32-make``` or something similar with win64(not tested).
