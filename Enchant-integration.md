This page documents development Nuspell integration in Enchant on Ubuntu **and is currently under development**

## Preparation

In order to develop in Enchant on the Nuspell provider, do the following steps. Install required packages with

    sudo apt-get install libltdl-dev libhunspell-dev libaspell-dev libunittest++-dev aspell-en hunspell-en automake autoconf pkg-config libtool g++-7 git

(Note: Enchant buils with g++ 5 and 6 at the moment. Building with 7 works but gives warnings. Need to discuss with Enchant developers what their plans are.)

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

(Note: running `ctest` needs to get added.)

Deinstall Ubuntu's Enchant packages with 

    dpkg -l|grep enchant
    sudo dpkg -P --force-all enchant libenchant-dev libenchant-voikko libenchant1c2a

Fork Enchant repo on https://github.com/AbiWord/enchant to the Nuspell organization and clone it with

    git clone https://github.com/nuspell/enchant

Set upstream repo with

    cd enchant
    git remote add upstream https://github.com/AbiWord/enchant.git

