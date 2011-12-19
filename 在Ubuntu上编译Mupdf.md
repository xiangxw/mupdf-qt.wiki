#### 下载源代码
从 http://code.google.com/p/mupdf/downloads/list 下载源代码，例如：mupdf-0.9-source.tar.gz

#### 安装第三方库
编译Mupdf需要安装以下库：freetype2, jbig2dec, libjpeg, openjpeg和zlib(MuPDF源代码包中的README中有说到)，我用的是Ubuntu 11.10

	sudo apt-get install libfreetype6-dev libjbig2dec0-dev libjpeg8-dev libopenjpeg-dev zlib1g-dev

#### 编译、安装

	make
	sudo make prefix=/usr/local/mupdf install
