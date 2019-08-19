This page documents development Nuspell integration in Enchant on Ubuntu **and is currently under development**

## Build and install Nuspell

In order to develop in Enchant on the Nuspell provider, do the following steps. Install required packages with

    sudo apt-get install libltdl-dev libhunspell-dev libaspell-dev libunittest++-dev libunittest++2 aspell-en hunspell-en-us automake autoconf pkg-config libtool g++ git aspell hunspell libltdl-dev ronn

Note that library versions might have increased meantime. (Note: Enchant buils with g++ 5 and 6 at the moment. Building with 7 and 8 works but gives warnings. Need to discuss with Enchant developers what their plans are.)

Install Nuspell development files with

    sudo apt-get install libnuspell-dev

but if this is not yet available, install with

    wget https://github.com/nuspell/nuspell/archive/v2.3.0.tar.gz
    tar xf v2.3.0.tar.gz
    cd nuspell-2.3.0
    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_SHARED_LIBS=ON ..
    make
    sudo make install

**Internet connection needed for `cmake` as it needs to pull Catch2 submodule!**

(Note: running `ctest` only works in a git clone at the moment, not in a build in a taball.)

Building with a specific version of the compiler can be done with e.g.

    cmake -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_SHARED_LIBS=ON -DCMAKE_C_COMPILER=/usr/bin/gcc-7 -DCMAKE_CXX_COMPILER=/usr/bin/g++-7 ..

or

    cmake -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_SHARED_LIBS=ON  -DCMAKE_C_COMPILER=/usr/bin/clang-8 -DCMAKE_CXX_COMPILER=/usr/bin/clang++-8 ..


## Deinstall Enchant

Deinstall Ubuntu's Enchant packages with 

    dpkg -l|grep enchant
    sudo dpkg -P --force-all enchant libenchant-dev libenchant-voikko libenchant1c2a

Note that this might make `apt-get` complain about unmet dependencies.

Check that no rogue installations exist

    find /usr -name '*enchant*'


## Fork Enhant

Fork Enchant repo on https://github.com/AbiWord/enchant to the Nuspell organization and clone it with

    git clone https://github.com/nuspell/enchant.git
    cd enchant

Set upstream repo with

    git remote add upstream https://github.com/AbiWord/enchant.git

If needed, checkout the commit to start from, e.g. the latest upstream commit

    git checkout 375c81ce5258f7c03e03d228f946ba10ca8c6e49


## Build and test Enchant

Build Enchant with

    ./bootstrap
    ./configure --enable-relocatable --prefix=/usr
    make
    make check
    sudo make install

**Internet connection needed for `./bootstrap` as it needs to pull gnulib submodule!**

Also test Enchant manually by running

    enchant-2 -l
    enchant-lsmod-2 -list-dicts


## Development

Now is the moment to make the needed changes. Use the build and test from above to see if all development was done properly.

Adding support for Nuspell results in changes in the following files:
* `.travis.yml`
* `AUTHORS`
* `NEWS`
* `README`
* `build-aux/appveyor-install.sh`
* `configure.ac`
* `index.html`
* `providers/Makefile.am`
* `providers/enchant_nuspell.cpp` (new file)
* `src/enchant.1.in`
* `src/enchant.h`
* `src/enchant.ordering`
* `tests/broker/enchant_broker_set_ordering_tests.cpp`

These changes can be committed to git and pushed to the fork repo.

Note that the building process itself results in changes in the following files:
* `gnulib`
* `m4/gnulib-cache.m4`
* `tests/.gitignore`

These files might need to be updated upstream or get ignored in a certain way.


## Restoring system

Go to the Enchant directory and run

    sudo make uninstall

CMake does not have an uninstall target. Go to the Nuspell directory and manually remove files listed in `build/install_manifest.txt`.

Reinstall Enchant with

    sudo apt-get install enchant libenchant-dev libenchant1c2a