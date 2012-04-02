This is test on Ubuntu 12.04 Beta2
#### Download source
You can download the mupdf library source from http://code.google.com/p/mupdf/downloads/list. For example, mupdf-1.0rc1-source.tar.gz and mupdf-thirdparty-2012-03-07.zip.

#### Install third party libraries
Make sure libx11-dev and libxext-dev are installed.

	sudo apt-get install libx11-dev libxext-dev

Copy unzip mupdf-1.0rc1-source.tar.gz, mupdf-thirdparty-2012-03-07.zip and copy thirdparty to mupdf-1.0rc1

#### Compile and install

    make
    sudo make prefix=/usr/local/mupdf install
