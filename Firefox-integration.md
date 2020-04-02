This page documents development of Nuspell integration in Firefox on Ubuntu 18.04 LTS and 19.04.


# 1 Build and install Nuspell

See [[Enchant integration|Enchant-integration#1-build-and-install-nuspell]] to install Nuspell.


# 2 Downloading Firefox


# 2.a From tarbal

Get download URL from
https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Source_Code/Downloading_Source_Archives
and download e.g. with

    wget https://archive.mozilla.org/pub/firefox/releases/72.0.2/source/

Extract and copy with

    tar xf firefox-72.0.2.source.tar.xz
    cp -a firefox-72.0.2 firefox-72.0.2.orig


# 3 Building Firefox

Install all prerequisists from
https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Simple_Firefox_build/Linux_and_MacOS_build_preparation

    sudo apt-get install rustc cargo libgtk2.0-dev libgtk-3-dev libgconf2-dev libdbus-glib-1-dev libpulse-dev yasm mercurial
    cargo install cbindgen

Add to `~/.bash_aliases` the line

    export PATH=~/.cargo/bin;$PATH

and reload with

    . ~/.bash_aliases

Then build with

    ./mach bootstrap

and choose `2` to not use artifacts and two times `Y` for installing packages.
Choose `Y` to use default build location. Then, choose `n` to disable build
telemetry. If needed, install mozilla-unified and rerun bootstrap with

    hg clone https://hg.mozilla.org/mozilla-unified
    ./mach bootstrap


**Rest of this page is currently under development!**

# 2.b From source packages

If `/etc/apt/sources.list` contains lines similar to

    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu disco main restricted universe multiverse
    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu disco-updates main restricted universe multiverse
    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu disco-backports main restricted universe multiverse
    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu disco-security main restricted universe multiverse

then make sure also that the source versions are included, e.g.

    deb-src http://nl.archive.ubuntu.com/ubuntu disco main restricted universe multiverse
    deb-src http://nl.archive.ubuntu.com/ubuntu disco-updates main restricted universe multiverse
    deb-src http://nl.archive.ubuntu.com/ubuntu disco-backports main restricted universe multiverse
    deb-src http://nl.archive.ubuntu.com/ubuntu disco-security main restricted universe multiverse

(Make sure to have 30 GBs of free disk space before running the next commands. Aborting the last command or running out of disk space during that command can lock up dozens of GB on an EXT4 partition! Still have to find a remedy for this as the sum of disk free and disk used is less than total disk capacity according to `df`.)

Then run the commands

    apt-get update
    apt-get dist-upgrade
    apt-get install build-dep firefox
    apt-src install firefox


TODO
