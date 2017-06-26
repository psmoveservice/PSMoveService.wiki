# Overview
This page will explain how to build the project from source on either Win10 or OS X. If all you want to do is run the service without modifications, you might instead consider downloading pre-built binaries from the [Release](https://github.com/cboulay/PSMoveService/releases) page.

# Downloading the source
**Don't download the source from the green "Clone or download" button!** The zip provided only contains the source from the `/src` folder and not the submodules in `/thirdparty`. This is a known issue with GitHub (we don't provide the zip file that this button generates). If you don't have a github client installed, get it from: https://desktop.github.com/

`git clone --recursive https://github.com/cboulay/PSMoveService.git`

`cd PSMoveService`

# Prerequisites and Build

* [Windows](#windows)
* [Mac OS](#MacOS)
* [Linux](#Linux)

## <a name="Windows">Windows</a>

Before you get started, think about whether you want to build for 32-bit or 64-bit architecture. SteamVR is 64-bit by default, so if you plan to use the openvr plugin then at least PSMoveClient should be 64-bit. The non-free closed-source CL Eye drivers only work on 32-bit; if you plan to use that then you should build PSMoveService for 32-bit. The below instructions are for 64-bit in MSVC 2015 but can be adapted to 32-bit and other versions of Visual Studio at the appropriate steps. For the majority of steps, the only difference is in choosing the correct [CMake generator](https://cmake.org/cmake/help/v3.5/manual/cmake-generators.7.html#visual-studio-generators).

### Prerequisites
1. [CMake](https://cmake.org/download/)
    * 3.6.1 works as of this writing.
1. Compiler - Visual Studio 14 2015
1. Boost
    * From [here](https://sourceforge.net/projects/boost/files/boost-binaries/1.61.0/), get boost_1_61_0-msvc-14.0-64.exe.
    * Also get boost_1_61_0-msvc-14.0-32.exe if you plan to make 32-bit builds.
    * Install to default `C:\local` (i.e., resulting in `C:\local\boost_1_61_0\`)
    * This path will be referred to BOOST_ROOT later
1. Optional: [CL Eye Driver](https://codelaboratories.com/products/eye/driver/) or [CL Eye SDK](https://codelaboratories.com/products/eye/sdk/)
    * Please see the table here [[PSEye-Software-Setup-(Windows)#overview]] to determine if you need these non-free closed-source drivers.

### Initial Setup Script

1. Run the InitialSetup_X64.bat Batch Script
    * This script will automatically configure and build the dependencies in the thirdparty folder.
    * It will ask you for the root install folder of Boost 1.61.
    * If you want to do a 32-bit build, run the 32-bit version of the InitialSetup.
      + NOTE: This will clear out all previously built intermediates in the /build and /deps folder
    * If you would rather do initial setup by hand, then proceed to the next step
2. After the initial setup phase, if you add source files or other CMake changes you can run `GenerateProjectFiles_X64.bat` to regenerate the PSMoveService solution.

### Manual Initial Setup (alternative to setup scripts)

1. protobuf
    * cd to thirdparty\protobuf
    * mkdir vsprojects & cd vsprojects
    * cmake -G "Visual Studio 14 2015 Win64" -Dprotobuf_DEBUG_POSTFIX="" -Dprotobuf_BUILD_TESTS=OFF ../cmake
        * Drop the Win64 from the generator argument if building for 32-bit
    * Open PSMoveService\thirdparty\protobuf\vsprojects\protobuf.sln
    * Select Release|x64 and Build > Rebuild Solution
    * Select Debug|x64 and Build > Rebuild Solution
    * For 64-bit PSMoveService:
        * `copy Debug\*.* x64\Debug`
        * `copy Release\*.* x64\Release`
1. libusb
    * Only necessary for PS3EYEDriver (Required in Mac and in Windows if using 64-bit PSMoveService)
    * Open PSMoveService\thirdparty\libusb\msvc\libusb_2015.sln
    * For each combination of Release/Debug * Win32/x64, right-click on libusb-1.0 (static) and Build.
    * Close this Visual Studio Solution.
1. SDL2
    * Optional - Only required if you are building the configuration client. Highly recommended.
    * `cd third_party/SDL2`
    * `mkdir build & cd build`
    * `cmake .. -G "Visual Studio 14 2015 Win64" -DDIRECTX=OFF -DDIRECTX=OFF -DSDL_STATIC=ON -DFORCE_STATIC_VCRT=ON -DEXTRA_CFLAGS="-MT -Z7 -DSDL_MAIN_HANDLED -DWIN32 -DNDEBUG -D_CRT_SECURE_NO_WARNINGS -DHAVE_LIBC -D_USE_MATH_DEFINES`
    * Open the solution (PSMoveService\thirdparty\SDL2\build\SDL2.sln)
    * For each Release/Debug target
        * Build the SLD2-static and SDL2main projects (Not the SDL2 project) 
1. Create Visual Studio project files
    * `cd ../../..`
    * `mkdir build && cd build`
    * `cmake -G "Visual Studio 14 2015 Win64" -DOpenCV_DIR="C:\OpenCV-3.1.0\build" -DBOOST_ROOT="C:\local\boost_1_61_0" -DBOOST_LIBRARYDIR="C:\local\boost_1_61_0\lib64-msvc-14.0" ..`

### Build

1. Open <path_to_repo>\build\PSMoveService.sln
1. Change to "Release" configuration
1. Rt-click on the OpenCV External project and build
  * This will download OpenCV 3.1 into the /deps folder and compile it
1. Rt-click on the PSMoveService solution and build (or do a "Build All..." from the build menu)
    
## <a name="Mac-OS">Mac OS</a>

### Prerequisites

1. Compiler
    * Tested with XCode/clang. gcc may work.
1. Homebrew
    * I am opting for a system install of dependent libraries where possible, instead of project-specific.
    * Install [homebrew](http://brew.sh/) if you do not already have it.
    * `brew update`
1. Eigen3
    * `brew install eigen`
1. OpenCV
    * `brew tap homebrew/science`
    * `brew install opencv3 --HEAD --without-test`
1. Boost
    * `brew install boost`
1. protobuf
    * `brew install protobuf`
1. libusb
    * Currently I am using brew's libusb (`brew install libusb`), but previously I had to build myself (can't remember why); see below.
    * `cd thirdparty/libusb`
    * `./autogen.sh`
    * `./configure`
    * `./configure` (yes, a second time)
    * `make`
1. Optional: SDL2
    * Optional - Only required if you are building the the configuration tool.
    * `brew install SDL2`
   
### Generate PSMoveService Xcode project files

1. `mkdir build && cd build`
1. `cmake .. -G Xcode`

### Build PSMoveService

1. Launch Xcode
1. Open <path_to_repo>\build\PSMoveService.xcodeproj
1. Go to "Product" > "Build" or hit <Command>-B

## <a name="Linux">Linux</a>

Tested with Ubuntu 16.04 AMD64

### Prerequisites

1. Build tools
    * `sudo apt-get install build-essential cmake git checkinstall pkg-config autoconf automake libtool`
1. OpenCV 3.2 prerequisites (Directions culled from [here](https://github.com/BVLC/caffe/wiki/OpenCV-3.2-Installation-Guide-on-Ubuntu-16.04))
    * `sudo apt-get install --assume-yes unzip ffmpeg qtbase5-dev python-dev python3-dev python-numpy python3-numpy libopencv-dev libgtk-3-dev libdc1394-22 libdc1394-22-dev libjpeg-dev libpng12-dev libtiff5-dev libjasper-dev libavcodec-dev libavformat-dev libswscale-dev libxine2-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev libv4l-dev libtbb-dev libfaac-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev libvorbis-dev libxvidcore-dev v4l-utils python-vtk liblapacke-dev libopenblas-dev libgdal-dev`
        * TODO: Trim this list to only things we need for OpenCV modules we need.
1. OpenCV 3.2
    * `cd ~` #change to a directory where you can download opencv
    * `git clone --branch 3.2.0 --depth 1 https://github.com/opencv/opencv.git`
    * `mkdir opencv/build && cd opencv/build`
    * Run cmake. Use the first option if you might use OpenCV for other projects. Use the second option if you are only using OpenCV with PSMoveService.
        * `cmake -DCMAKE_BUILD_TYPE=RELEASE -DCMAKE_INSTALL_PREFIX=/usr/local -DFORCE_VTK=ON -DWITH_TBB=ON -DWITH_V4L=ON -DWITH_QT=ON -DWITH_OPENGL=ON -DWITH_CUBLAS=ON -DCUDA_NVCC_FLAGS="-D_FORCE_INLINES" -DWITH_GDAL=ON -DWITH_XINE=ON -DBUILD_EXAMPLES=ON ..`
        * `cmake -DCMAKE_BUILD_TYPE=RELEASE -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_DOCS=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_SHARED_LIBS=OFF -DBUILD_TESTS=OFF -DBUILD_WITH_DEBUG_INFO=OFF -DBUILD_opencv_apps=OFF -DBUILD_opencv_ml=OFF -DBUILD_opencv_objdetect=OFF -DBUILD_opencv_photo=OFF -DBUILD_opencv_python2=OFF -DBUILD_opencv_python3=OFF -DBUILD_opencv_ts=OFF -DBUILD_opencv_video=OFF -DWITH_FFMPEG=OFF -DWITH_JASPER=OFF -DWITH_OPENEXR=OFF -DWITH_TIFF=OFF ..`
    * `make -j $(($(nproc) + 1))`
    * `sudo checkinstall`
        * Alternatively:
            * `sudo make install`
            * `sudo /bin/bash -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf'`
            * `sudo ldconfig`
            * `sudo apt-get update`
1. Boost
    * apt-get didn't work for me because the supplied static libs were not compiled with -fPIC
        * If it would work, we'd use this: `sudo apt-get install libboost-all-dev` (this gets 1.58 at the time of this writing)
    * Manual way...
        * `wget -O ~/boost.tar.bz2 "https://dl.bintray.com/boostorg/release/1.64.0/source/boost_1_64_0.tar.bz2"`
        * `tar xvfj boost.tar.bz2`
        * `cd boost_1_64_0`
        * `./bootstrap.sh CXXFLAGS=-fPIC`
        * TODO: Select only needed modules.
        * `sudo ./b2 cxxflags=-fPIC link=static threading=multi -a install`
1. Protobuf (Directions culled from [here](https://github.com/google/protobuf/blob/master/src/README.md))
    * `sudo apt-get install autoconf automake libtool curl make g++ unzip`
    * `cd ~`
    * `git clone --branch v3.3.0 --depth 1 https://github.com/google/protobuf.git`
    * `cd protobuf`
    * `./autogen.sh`
    * `./configure --enable-shared --with-pic`
    * `make -j $(($(nproc) + 1))`
    * `make check`
    * `sudo make install`
    * `sudo ldconfig` to refresh shared library cache.
1. SDL2
    * `sudo apt-get install libsdl2-dev`

### Generate project files

1. `cd ~/PSMoveService
1. `mkdir build && cd build`
1. `cmake -DBOOST_ROOT=/usr/local ..`
1. `make ..`
