This page documents development of Nuspell integration in Enchant on Ubuntu
18.04 LTS and 19.10.


# 1 Build and install Nuspell

In order to develop in Enchant on the Nuspell provider, do the following steps.

Check that no rogue or previous installations of Nuspell exist with

    find /usr -name '*nuspell*'

If any installations of Nuspell are manually removed, make sure to also do

    sudo ldconfig

Now, install Nuspell development files with

    sudo apt-get --reinstall install libnuspell-dev

but if this is not yet available, install with

    sudo apt-get install git g++ cmake libboost-locale-dev libicu-dev
    wget https://github.com/nuspell/nuspell/archive/v3.0.0.tar.gz
    tar xf v3.0.0.tar.gz
    cd nuspell-3.0.0
    mkdir build
    cd build
    cmake -DBUILD_SHARED_LIBS=ON ..
    make
    sudo make install
    sudo ldconfig
    cd ../..

The unit tests are not supported when installing from a tarball, as that
requires cmake to use an internet connection to pull the Catch2 submodule.
Hence, `make test` contains no tests.

Building with a specific version of a specific compiler can be done with e.g.

    cmake -DBUILD_SHARED_LIBS=ON -DCMAKE_C_COMPILER=/usr/bin/gcc-7 -DCMAKE_CXX_COMPILER=/usr/bin/g++-7 ..

or

    cmake -DBUILD_SHARED_LIBS=ON  -DCMAKE_C_COMPILER=/usr/bin/clang-8 -DCMAKE_CXX_COMPILER=/usr/bin/clang++-8 ..

Note that `-DBUILD_SHARED_LIBS=ON` is needed to build `nuspell.a` and
`nuspell.so*`

The installation can be tested with

    nuspell -D

which reports the search paths and installed dictionaries.


# 2 Deinstall rogue local installations of Enchant

Check that no rogue local installations of Enchant exist with

    find /usr/local -name '*enchant*'

If any installations of Enchant are manually removed, make sure to also do

    sudo ldconfig


# 3 Fork Enchant

Install needed packages with

    sudo apt-get install git g++ automake autoconf pkg-config libtool m4 libglib2.0-dev libltdl-dev libhunspell-dev libaspell-dev libunittest++-dev hunspell-en-us hunspell-fr-comprehensive

Create a fork of the Enchant repo on https://github.com/AbiWord/enchant and
clone it with

    git clone https://github.com/nuspell/enchant.git


# 4 Build and test Enchant

Read the [build instructions](https://github.com/AbiWord/enchant/blob/master/HACKING).
Then build Enchant according to those with

    cd enchant
    ./bootstrap
    ./configure --enable-relocatable
    make
    make check
    sudo dpkg -P hunspell-fr-comprehensive
    make check
    sudo apt-get install hunspell-fr-comprehensive
    sudo make install
    sudo ldconfig

Note that an internet connection is needed for `./bootstrap` as it needs to pull
the gnulib submodule. The line *strap: warning: Consider installing
git-merge-changelog from gnulib.* can be ignored.

Note that the removal and installation of `hunspell-fr-comprehensive` is needed
until https://github.com/AbiWord/enchant/issues/231 has been resolved.

Also test Enchant manually by running

    enchant-2

which should print a synopsis

    enchant-lsmod-2

which should list the supported providers

    enchant-lsmod-2 -list-dicts

which should list the dictionaries of the supported providers.


# 5 Development

Now is the moment to make the needed changes. Use the build and test (i.e.
`make -j && make -j check`) from above to verify development was done properly.

Support for Nuspell relates mainly to the following files:
* `AUTHORS` by adding Nuspell provider author
* `README` by adding Nuspell provider, provider descriptions and location of
Nuspell personal dictionaries
* `configure.ac` by adding standard provider Nuspell
* `index.html` by adding Nuspell provider and provider URLs
* `providers/Makefile.am` by adding Nuspell provider build instructions with the
C++17 flag
* `src/enchant.1.in` by adding Nuspell to ordering examples
* `src/enchant.h` by adding Nuspell provider to API documentation
* `src/enchant.ordering` by adding Nuspell provider to ordering
* `providers/enchant_nuspell.cpp` holding the Nuspell provider implementation
* `tests/broker/enchant_broker_set_ordering_tests.cpp` by adding Nuspell
provider to ordering test fixture


# 6 Restoring system

Go to the Enchant directory and run `sudo make uninstall`. CMake does not have
an uninstall target. Go to the Nuspell directory and manually remove files
listed in `build/install_manifest.txt`. Make sure to do `sudo ldconfig`
afterwards again.
