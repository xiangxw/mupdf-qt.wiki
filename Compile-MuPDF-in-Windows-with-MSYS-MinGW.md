#### Installing MSYS/MinGW 
Install MSYS and MinGW (http://www.mingw.org/wiki/Getting_Started). Using the Graphical User Interface Installer, [mingw-get-install](https://sourceforge.net/projects/mingw/files/Installer/mingw-get-inst/), is recommended. During installation, "checking/ticking" the following is recommended:

1. C Compiler
2. C++ Compiler
3. MSYS Basic System
4. MinGW Developer Toolkit

For reference, this [link](http://www.multigesture.net/articles/how-to-install-mingw-msys-and-eclipse-on-windows/) shows how to install MSYS/MinGW with "images" included.

#### Download MuPDF Source
Download the source from [http://code.google.com/p/mupdf/downloads/list](http://code.google.com/p/mupdf/downloads/list). Then extract it.

#### Building MuPDF
Open MinGW Shell (Start Menu -> All Programs -> MinGW -> MinGW Shell) then `cd` to MuPDF source directory

     `cd path/to/mupdf/source`

execute `make`

     `make BUILD=debug NOX11=yes`

For release, just change "debug" to "release". NOX11 is necessary since X11 headers are not available in Windows. Note that this will not build the "app" packaged with the MuPDF source.

#### That's it!
The ".a" binaries are available inside the "build" folder.

1. libfitz.a
2. libfreetype.a
3. libjbig2dec.a
4. libjpeg.a
5. libopenjpeg.a
6. libz.a