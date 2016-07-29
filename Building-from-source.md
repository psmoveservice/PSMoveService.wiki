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
1. Compiler
    * Version of visual studio that matches OpenCV and Boost precompiled binaries.
        * Visual Studio 12 2013 is required by OpenCV 3.0.0 pre-compiled binaries.
        * Visual Studio 14 2015 is required by OpenCV 3.1
        * Boost 1.61 has binaries for 32/64-bit MSVC from ver 8 (2005) to 14 (2015)
        * The remaining instructions assume Visual Studio 14
1. OpenCV
    * I am opting for a system install of opencv instead of project-specific.
    * Download [OpenCV 3.1](http://sourceforge.net/projects/opencvlibrary/files/opencv-win/3.1.0/opencv-3.1.0.exe/download)
    * The CMake scripts assume you install to the default directory (C:\OpenCV-3.1.0).
    If not, you will have to add a `-DOpenCV_DIR=<install dir>\build` flag to your cmake command.
1. Boost
    * From [here](https://sourceforge.net/projects/boost/files/boost-binaries/1.61.0/), get boost_1_61_0-msvc-14.0-32.exe and/or -64.exe.
    * Install to default `C:\local` (i.e., resulting in `C:\local\boost_1_61_0\`)
    * This path will be referred to BOOST_ROOT later
1. Optional: [CL Eye Driver](https://codelaboratories.com/products/eye/driver/) or [CL Eye SDK](https://codelaboratories.com/products/eye/sdk/)
    * Please see the table here [[PSEye-Software-Setup-(Windows)#overview]] to determine if you need these non-free closed-source drivers.

### Automated Setup

1. InitialSetup_X64.bat or InitialSetup_Win32.bat Batch Script
    * The `InitialSetup_X64.bat` in the root folder will automatically configure and build the dependencies in the thirdparty folder.
    * It will ask you for the root install folders of Boost and OpenCV.
    * After the initial setup phase, if you add source files or other CMake changes you can run `GenerateProjectFiles.bat` to regenerate the PSMoveService solution.
    * If you would rather do initial setup by hand, then proceed to the next step

### Alternative Manual Setup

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
1. Rt-click on the project and build
    
## <a name="Mac-OS">Mac OS</a>

### Prerequisites

1. Compiler
    * Tested with XCode/clang. gcc may work.
1. Homebrew
    * I am opting for a system install of dependent libraries where possible, instead of project-specific.
    * Install [homebrew](http://brew.sh/) if you do not already have it.
1. OpenCV
    * `brew update`
    * `brew tap homebrew/science`
    * `brew install opencv3`
1. Boost
    * `brew install boost`
1. protobuf
    * `brew install protobuf --devel` or `sudo port install protobuf3-cpp` if using macports.
    * It will likely be necessary to drop the --devel flag after >= 3.0 becomes stable.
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
1. `cmake -G Xcode ..`

### Build PSMoveService

1. Launch Xcode
1. Open <path_to_repo>\build\PSMoveService.xcodeproj
1. Go to "Product" > "Build" or hit <Command>-B

## <a name="Linux">Linux</a>

Tested with Ubuntu 16.04 AMD64

### Prerequisites

1. Build tools
    * `sudo apt-get install build-essential cmake git checkinstall autoconf automake libtool`
1. OpenCV 3.1 (Directions culled from [here](https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-or-15.10-OpenCV-3.1-Installation-Guide))
    * `sudo apt-get install libopencv-dev libgtk-3-dev libdc1394-22 libdc1394-22-dev libjpeg-dev libpng12-dev libtiff5-dev libavcodec-dev libavformat-dev libswscale-dev libxine2-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libv4l-dev libtbb-dev qtbase5-dev libfaac-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev libvorbis-dev libxvidcore-dev x264 v4l-utils unzip`
        * TODO: Trim this list
    * `cd ~` #change to a directory where you can download opencv
    * `git clone --branch 3.1.0 https://github.com/opencv/opencv.git`
    * `mkdir opencv/build && cd opencv/build`
    * `cmake -DCMAKE_INSTALL_PREFIX=/usr/local -DBUILD_SHARED_LIBS=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_TESTS=OFF -DBUILD_DOCS=OFF  -DBUILD_opencv_apps=OFF -DBUILD_opencv_calib3d=ON -DBUILD_opencv_flann=ON -DBUILD_opencv_features2d=ON -DBUILD_opencv_objdetect=OFF -DBUILD_opencv_photo=OFF -DBUILD_opencv_ts=OFF -DBUILD_opencv_ml=OFF -DBUILD_opencv_video=OFF -DBUILD_opencv_java=OFF -DWITH_OPENEXR=OFF -DWITH_FFMPEG=OFF -DWITH_JASPER=OFF -DWITH_TIFF=OFF -DBUILD_opencv_python2=OFF -DBUILD_opencv_python3=OFF ..`
    * `make`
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
        * `wget -O ~/boost.tar.bz2 "http://downloads.sourceforge.net/project/boost/boost/1.61.0/boost_1_61_0.tar.bz2"`
        * `tar xvfj boost.tar.bz2`
        * `cd boost_1_61_0`
        * `./bootstrap.sh CXXFLAGS=-fPIC`
        * TODO: Select only needed modules.
        * `sudo ./b2 cxxflags=-fPIC link=static threading=multi -a install`
1. Protobuf (Directions culled from [here](https://github.com/google/protobuf/blob/master/src/README.md))
    * `cd ~`
    * `git clone --branch v3.0.0-beta-4 https://github.com/google/protobuf.git`
    * `cd protobuf`
    * `./autogen.sh`
    * `./configure --enable-shared --with-pic`
    * `make`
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
