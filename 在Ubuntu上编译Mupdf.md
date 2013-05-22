#### 下载源代码
从 http://code.google.com/p/mupdf/downloads/list 下载源代码，例如：mupdf-1.2-source.zip.

#### 安装第三方库
第三方库已经包含在源代码的thirdparty目录下

还要确保已经安装build-essential, pkg-config, libx11-dev和libxext-dev

	sudo apt-get install build-essential pkg-config libx11-dev libxext-dev

#### 编译

	make

or

	make build=release

#### 安装

	sudo make prefix=/usr install

or

	sudo make build=release prefix=/usr install
