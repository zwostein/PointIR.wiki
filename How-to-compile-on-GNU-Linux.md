This is a quick reference on how to compile PointIR.


1. Install dependencies.
   * DBus
   * OpenCV
   * liblo (optional, needed for TUIO output module and can be disabled)
   * SDL2 (optional, also included as submodule)

2. Clone the repository and its submodules:

        git clone https://github.com/zwostein/PointIR.git
        cd PointIR
        git submodule init
        git submodule update


3. Create a build directory and compile the sources:

        mkdir build
        cd build
        cmake ..

   At this point you might want to run `ccmake ..` to change some options in the build system.

   If you are done start the compilation:

        make


4. Install as root:

        make install
