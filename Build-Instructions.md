# Cross-compilation from Ubuntu Linux using MXE
### NOTE: These build instructions are unsupported!!!
## Setup MXE
1. Install MXE dependencies
 * `sudo apt-get install autoconf automake autopoint bash bison bzip2 cmake flex
        gettext git g++ g++-multilib gperf intltool libc6-dev-i386 libffi-dev libtool
        libltdl-dev libssl-dev libxml-parser-perl make openssl patch perl pkg-config
        python ruby scons sed unzip wget xz-utils`
2. Clone MXE repository
 * `clone https://github.com/mxe/mxe.git`
3. Install Windows Qt5 and OpenCV dependencies
 * `cd mxe`
 * `make make qtbase qtconnectivity qtserialport opencv MXE_TARGETS='i686-w64-mingw32.shared'`
4. Add mxe binaries to path
 * `export PATH=$PATH:<PATH_TO_MXE>/mxe/usr/bin`
 * Add to `.bashrc` or `.profile` to make permanent
5. Workaround for OpenCV CMake module bug as of May 11, 2015
 * `cp mxe/usr/i686-w64-mingw32.shared/lib/*.cmake mxe/usr/i686-w64-mingw32.shared/`

## Build opentrack using CMake
1. Prepare build directory
 * `git clone https://github.com/opentrack/opentrack.git`
 * `cd opentrack && mkdir build && cd build`
2. Generate Makefile
 * `cmake -DCMAKE_TOOLCHAIN_FILE=$(pwd)/../cmake/mxe-mingw-w64.cmake -DCMAKE_PREFIX_PATH=<PATH_TO_MXE>/mxe/usr/i686-w64-mingw32.shared/qt5 ..`
3. Workaround for OpenCV CMake module bug as of May 11, 2015
 * CMake fails to find OpenCV library because of incorrect module search path
 * Manually edit `CMakeCache.txt` file
  * Change `OpenCV_DIR` and `OpenCV_CONFIG_PATH` from "`mxe/usr/i686-w64-mingw32.shared/`" to "`mxe/usr/i686-w64-mingw32.shared/lib`"
  * Re-run above cmake command
  * CMake should generate Makefile
4. Compile opentrack
 * `make`
 * **NOTE:** Running the opentrack binary will require copying several DLLs from MXE to the build directory, as well as the Qt5 platforms directory and the other required files (dummy TrackIR executable, supported games .csv, etc).