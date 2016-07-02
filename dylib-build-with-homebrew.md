## libjpeg.8.dylib
    brew edit jpeg-turbo

Add

    ENV.append_to_cflags "-fexceptions"

before `./configure` line. (The -fexceptions is here since our JPEG JNI code is C++ and uses exceptions. Since C code doesn't have exceptions on by default, we have to turn it on manually so exceptions can propagate through C functions.)

    brew install jpeg-turbo --build-from-source
    cp /usr/local/opt/jpeg-turbo/lib/libjpeg.8.dylib macosx/lib/x86_64/
    install_name_tool -id libjpeg.8.dylib macosx/lib/x86_64/libjpeg.8.dylib

## libtiff.5.dylib
    brew edit libtiff

Replace all `"jpeg"` occurrences with `"jpeg-turbo"`.

    brew install libtiff --build-from-source
    cp /usr/local/lib/libtiff.5.dylib macosx/lib/x86_64/
    install_name_tool -id libtiff.5.dylib macosx/lib/x86_64/libtiff.5.dylib
    install_name_tool -change "/usr/local/opt/jpeg-turbo/lib/libjpeg.8.dylib" libjpeg.8.dylib macosx/lib/x86_64/libtiff.5.dylib

## liblcms2.2.dylib
    brew install lcms2 --build-from-source
    cp /usr/local/lib/liblcms2.2.dylib macosx/lib/x86_64/
    install_name_tool -id liblcms2.2.dylib macosx/lib/x86_64/liblcms2.2.dylib

## libiomp5.dylib
    brew install clang-omp++
    cp /usr/local/opt/libiomp/lib/libiomp5.dylib macosx/lib/x86_64/
    install_name_tool -id libiomp5.dylib macosx/lib/x86_64/libiomp5.dylib
    install_name_tool -change "/usr/local/opt/libiomp/lib/libiomp5.dylib" libiomp5dylib macosx/lib/x86_64/libiomp5.dylib
