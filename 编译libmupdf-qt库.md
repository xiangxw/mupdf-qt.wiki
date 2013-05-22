#### CMake
创建build目录并运行CMake:

	mkdir build
	cd build
	cmake ..

#### MuPDF
###### MuPDF_ROOT
如果CMake不能找到MuPDF，添加一个环境变量MuPDF_ROOT（MuPDF的安装目录），确保安装目录下存在以下文件：

	include/fitz.h
	include/fitz-internal.h
	include/memento.h
	include/mupdf.h
	include/mupdf-internal.h
	include/mucbz.h
	include/muxps.h
	include/muxps-internal.h

同时lib目录下存在以下库文件：

	fitz
	freetype
	jbig2dec
	jpeg
	openjpeg
	z

然后再次运行CMake:

	cmake ..

###### MuPDF_SRC
如果CMake不能找到MuPDF，还有另外一个选择，你可以添加一个环境变量MuPDF_SRC，这个目录是MuPDF的源文件所在目录，MuPDF库必须已经编译好（可以不安装）

然后再次运行CMake:

	cmake ..

#### Make
Finally, run command:

	make
