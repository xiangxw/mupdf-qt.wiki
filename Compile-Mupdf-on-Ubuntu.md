#### Download source
You can download the mupdf library source from http://code.google.com/p/mupdf/downloads/list. For example, mupdf-1.3-source.zip.

#### Third party libraries
Third party libraries are already included in thirdparty directory.

Make sure build-essential, pkg-config, libx11-dev and libxext-dev are installed.

	sudo apt-get install build-essential pkg-config libx11-dev libxext-dev

#### Compile

	make

or

	make build=release

#### Install

	sudo make prefix=/usr install
or

	sudo make build=release prefix=/usr install
