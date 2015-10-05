1. `apt-cyg install cmake libglib2.0-devel pkg-config`
1. `git clone --depth 1 git://git.code.sf.net/p/lensfun/code lensfun-code`
1. `mkdir cmake_build`
1. `cd cmake_build`
1. `export PKG_CONFIG_PATH=/usr/x86_64-w64-mingw32/sys-root/mingw/lib/pkgconfig/:/usr/x86_64-w64-mingw32/sys-root/mingw/share/pkgconfig/`
1. `export PKG_CONFIG=/usr/bin/x86_64-w64-mingw32-pkg-config`
1. `export CC=/usr/bin/x86_64-w64-mingw32-gcc`
1. `export CXX=/usr/bin/x86_64-w64-mingw32-g++`
1. `cmake ..`
1. `make`
1. `make install`

