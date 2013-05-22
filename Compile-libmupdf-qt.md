#### CMake
Create a build directory and run CMake:

	mkdir build
	cd build
	cmake ..

#### MuPDF
###### MuPDF_ROOT
If CMake can not find MuPDF, add a environment variable named MuPDF_ROOT where MuPDF is installed. Make sure following header files are contained:

	include/fitz.h
	include/fitz-internal.h
	include/memento.h
	include/mupdf.h
	include/mupdf-internal.h
	include/mucbz.h
	include/muxps.h
	include/muxps-internal.h

and following libraries in lib directory:

	fitz
	freetype
	jbig2dec
	jpeg
	openjpeg
	z

Then, run CMake again with ```cmake ..```.

###### MuPDF_SRC
If CMake can not find MuPDF, another choice is to add a environment variable named MuPDF_SRC where MuPDF source code is contained(MuPDF has been builded already).

Then, run CMake again with ```cmake ..```.

#### Make
Finally, run command:

	make
