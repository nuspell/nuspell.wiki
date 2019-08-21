This page documents development of Nuspell integration in Enchant on Ubuntu 18.04 LTS and 19.04.

# 1 Build and install Nuspell

In order to develop in Enchant on the Nuspell provider, do the following steps.

Check that no rogue installations exist with `find /usr -name '*nuspell*'`. If any installations of Nuspell are manually removed, make sure to also do `sudo ldconfig`.

Install Nuspell development files with

    sudo apt-get install libnuspell-dev

but if this is not yet available, install with

    sudo apt-get install git g++ cmake libboost-locale-dev libicu-dev
    wget https://github.com/nuspell/nuspell/archive/v2.3.0.tar.gz
    tar xf v2.3.0.tar.gz
    cd nuspell-2.3.0
    mkdir build
    cd build
    cmake -DBUILD_SHARED_LIBS=ON ..
    make
    sudo make install
    sudo ldconfig
    cd ../..

**Internet connection needed for `cmake` as it needs to pull Catch2 submodule!**

Building with a specific version of the compiler can be done with e.g.

    cmake -DBUILD_SHARED_LIBS=ON -DCMAKE_C_COMPILER=/usr/bin/gcc-7 -DCMAKE_CXX_COMPILER=/usr/bin/g++-7 ..

or

    cmake -DBUILD_SHARED_LIBS=ON  -DCMAKE_C_COMPILER=/usr/bin/clang-8 -DCMAKE_CXX_COMPILER=/usr/bin/clang++-8 ..

Tests should be done with

    nuspell -D

which reports the installed Hunspell dictionaries. The unit tests are currently not supported when installing from a tarball.

# 2 Deinstall Enchant

Deinstall Ubuntu's Enchant packages with 

    dpkg -l|grep enchant
    sudo dpkg -P --force-all enchant libenchant-dev libenchant-voikko libenchant1c2a

Note that this might make `apt-get` complain about unmet dependencies.

Check that no rogue installations exist with `find /usr -name '*enchant*'`. If any installations of Enchant are manually removed, make sure to also do `sudo ldconfig`.

# 3 Fork Enchant

Install needed packages with

    sudo apt-get install git g++ automake autoconf pkg-config libtool m4 libltdl-dev libhunspell-dev libaspell-dev libunittest++-dev

Create a fork of the Enchant repo on https://github.com/AbiWord/enchant and clone it with

    git clone https://github.com/nuspell/enchant.git

# 4 Build and test Enchant

Build Enchant with

    cd enchant
    ./bootstrap
    ./configure --enable-relocatable
    make
    make check
    sudo make install
    sudo ldconfig

**Internet connection needed for `./bootstrap` as it needs to pull gnulib submodule!**

Also test Enchant manually by running

    enchant-lsmod-2
    enchant-lsmod-2 -list-dicts

# 5 Development

Now is the moment to make the needed changes. Use the build and test from above to see if all development was done properly.

Support for Nuspell relates mainly to the following files:
* `configure.ac`
* `providers/Makefile.am`
* `providers/enchant_nuspell.cpp`
* `src/enchant.h`
* `src/enchant.ordering`
* `tests/broker/enchant_broker_set_ordering_tests.cpp`
* `tests/enchant_providers/Dictionary/dictionary_suggest.cpp`

See also various documentation files and for CI:
* `.travis.yml`
* `build-aux/appveyor-install.sh`

Note that the building process itself results in changes in the following files:
* `gnulib`
* `m4/gnulib-cache.m4`
* `tests/.gitignore`

These files might need to be updated upstream or get ignored in a certain way.

Before making any pull requests, discuss with the maintainer of Enchant if these sould be split up or not.

# 6 Restoring system

Go to the Enchant directory and run `sudo make uninstall`. CMake does not have an uninstall target. Go to the Nuspell directory and manually remove files listed in `build/install_manifest.txt`. Make sure to do `sudo ldconfig` afterwards again. Then reinstall the Enchant packages `enchant libenchant-dev libenchant1c2a`.