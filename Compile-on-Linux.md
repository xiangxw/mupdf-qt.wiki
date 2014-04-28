#### Install tools and thirdparty libraries
You should install some tools and thirdparty libraries. For Ubuntu users, you can use the following command(similar for other Linux users):

    sudo apt-get install build-essential pkg-config cmake libx11-dev libxext-dev libfreetype6-dev

#### Clone source code

    git clone https://github.com/xiangxw/mupdf-qt.git
    cd mupdf-qt
    git submodule update --init --recursive

#### Compile MuPDF Source

    cd mupdf
    make
    
#### Compile mupdf-qt

    cd ..
    mkdir build
    cd build
    cmake ..
    make
