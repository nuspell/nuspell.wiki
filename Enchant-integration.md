This page documents development of Nuspell integration in Enchant on Ubuntu
18.04 LTS and 19.10.


# 1 Build and install Nuspell

In order to develop in Enchant on the Nuspell provider, do the following steps.

Check that no rogue or previous installations of Nuspell exist with

    find /usr -name '*nuspell*'

If any installations of Nuspell are manually removed, make sure to also do

    sudo ldconfig


## 1.a From distribution

Now, install Nuspell development files from a distribution with

    sudo apt-get --reinstall install libnuspell-dev


## 1.b From PPA

Add the PPA from https://launchpad.net/~nuspell/+archive/ubuntu/ppa and use the
installation command fom above.


## 1.c From package files

Install manually created or download backage files with

    sudo dpkg -i libnuspell-dev_3*.deb libnuspell3_3*.deb

## 1.d From source

If none of the other options work, install with

    sudo apt-get install g++ cmake libboost-locale-dev libicu-dev ronn
    wget https://github.com/nuspell/nuspell/archive/v3.1.0.tar.gz
    tar xf v3.1.0.tar.gz
    cd nuspell-3.1.0
    mkdir build
    cd build
    cmake -DBUILD_SHARED_LIBS=ON -DBUILD_TESTING=OFF ..
    cmake --build .
    sudo cmake --build . --target install
    sudo ldconfig
    cd ../..

The unit tests are not supported when installing from a tarball, as that
requires cmake to use an internet connection to pull the Catch2 submodule.
Hence, `make test` contains no tests.

Building with a specific version of a specific compiler can be done with e.g.

    cmake -DBUILD_SHARED_LIBS=ON -DBUILD_TESTING=OFF -DCMAKE_C_COMPILER=/usr/bin/gcc-7 -DCMAKE_CXX_COMPILER=/usr/bin/g++-7 ..

or

    cmake -DBUILD_SHARED_LIBS=ON -DBUILD_TESTING=OFF -DCMAKE_C_COMPILER=/usr/bin/clang-8 -DCMAKE_CXX_COMPILER=/usr/bin/clang++-8 ..

Note that `-DBUILD_SHARED_LIBS=ON` is needed to build `nuspell.a` and
`nuspell.so*`. `-DBUILD_TESTING=OFF` is needed to prevent testing and therefore
downloading of Catch2 via git.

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

Subsequently, get upstream with

    cd enchant
    git remote add upstream https://github.com/AbiWord/enchant.git
    git fetch upstream

So that when needed, rebase with upstream is possible with

    git rebase -i upstream/master
    git push -f origin


# 4 Build and test Enchant

Read the [build instructions](https://github.com/AbiWord/enchant/blob/master/HACKING).
Then build Enchant according to those with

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
* [`AUTHORS`](https://github.com/AbiWord/enchant/blob/master/AUTHORS) by adding
Nuspell provider author
* [`README`](https://github.com/AbiWord/enchant/blob/master/README) by adding
Nuspell provider, provider descriptions and location of personal dictionaries
* [`configure.ac`](https://github.com/AbiWord/enchant/blob/master/configure.ac)
by adding standard provider Nuspell
* [`index.html`](https://github.com/AbiWord/enchant/blob/master/index.html) by
adding Nuspell provider and provider URLs
* [`providers/Makefile.am`](https://github.com/AbiWord/enchant/blob/master/providers/Makefile.am)
by adding Nuspell provider build instructions with the C++17 flag
* [`src/enchant.1.in`](https://github.com/AbiWord/enchant/blob/master/src/enchant.1.in)
by adding Nuspell to ordering examples
* [`src/enchant.h`](https://github.com/AbiWord/enchant/blob/master/src/enchant.h)
by adding Nuspell provider to API documentation
* [`src/enchant.ordering`](https://github.com/AbiWord/enchant/blob/master/src/enchant.ordering)
by adding Nuspell provider to ordering
* [`providers/enchant_nuspell.cpp`](https://github.com/AbiWord/enchant/blob/master/providers/enchant_nuspell.cpp)
holding the Nuspell provider implementation
* [`tests/broker/enchant_broker_set_ordering_tests.cpp`](https://github.com/AbiWord/enchant/blob/master/tests/broker/enchant_broker_set_ordering_tests.cpp)
by adding Nuspell provider to ordering test fixture

[Version 2.2.8](https://github.com/AbiWord/enchant/releases/tag/v2.2.8) of
Enchant that was released on 27th of February 2020 contains the Nuspell
integration.


# 6 Improvements

When all is in major distributions, the ordering of Nuspell with regard to other
spell checkers could be improved, i.e. given a higher priority.


# 7 Restoring system

Go to the Enchant directory and run `sudo make uninstall`. CMake does not have
an uninstall target. Go to the Nuspell directory and manually remove files
listed in `build/install_manifest.txt`. Make sure to do `sudo ldconfig`
afterwards again.
