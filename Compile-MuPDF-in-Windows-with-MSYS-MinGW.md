#### Installing MSYS/MinGW 
Install MSYS and MinGW (http://www.mingw.org/wiki/Getting_Started). Using the Graphical User Interface Installer, [mingw-get-setup.exe](http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download), is recommended. During installation, "checking/ticking" the following in "Basic Setup" is recommended:

1. mingw32-base
2. mingw32-gcc-g++
3. msys-base
4. mingw-developer-toolkit

For reference, this [link](http://www.multigesture.net/articles/how-to-install-mingw-msys-and-eclipse-on-windows/) shows how to install MSYS/MinGW with "images" included.

#### Download MuPDF Source
Download the source from [http://code.google.com/p/mupdf/downloads/list](http://code.google.com/p/mupdf/downloads/list). Then extract it.

#### Building MuPDF
Open MinGW Shell (Start Menu -> All Programs -> MinGW -> MinGW Shell) then `cd` to MuPDF source directory

     `cd path/to/mupdf/source`

execute `make`

     `make build=debug NOX11=yes`

For release, just change "debug" to "release". NOX11 is necessary since X11 headers are not available in Windows. Note that this will not build the "app" packaged with the MuPDF source.

#### That's it!
The ".a" binaries are available inside the "build" folder.

1. libfitz.a
2. libfreetype.a
3. libjbig2dec.a
4. libjpeg.a
5. libopenjpeg.a
6. libz.a