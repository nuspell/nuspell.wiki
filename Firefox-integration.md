This page documents development of Nuspell integration in Firefox on Ubuntu 18.04 LTS and 19.04.

**This page is currently under development!**

# 1 Build and install Nuspell

See [[Enchant integration|Enchant-integration#1-build-and-install-nuspell]] to install Nuspell.

# 2 Download Firefox source packages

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

Then run the commands

    apt-get update
    apt-get dist-upgrade
    apt-get install build-dep firefox
    apt-src install firefox

# 3 Building Firefox

TODO