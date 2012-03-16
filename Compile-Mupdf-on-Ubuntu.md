#### Download source
You can download the mupdf library source from http://code.google.com/p/mupdf/downloads/list. For example, mupdf-0.9-source.tar.gz.

#### Install third party libraries
Compile mupdf from source will need several third party libraries: freetype2, jbig2dec, libjpeg, openjpeg, and zlib(described in README which lies in mupdf source package). You can install these libraries on Ubuntu using following command(tested on Ubuntu 11.10).

    sudo apt-get install libfreetype6-dev libjbig2dec0-dev libjpeg62-dev libopenjpeg-dev zlib1g-dev

Make sure build-essential, pkg-config, libx11-dev and libxext-dev are installed.

	sudo apt-get install build-essential pkg-config libx11-dev libxext-dev

#### Compile and install

    make
    sudo make prefix=/usr/local/mupdf install
