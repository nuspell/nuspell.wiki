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

(Make sure to have 30 GBs of free disk space before running the next commands. Aborting the last command or running out of disk space during that command can lock up dozens of GB on an EXT4 partition! Still have to find a remedy for this as the sum of disk free and disk used is less than total disk capacity according to `df`.)

Then run the commands

    apt-get update
    apt-get dist-upgrade
    apt-get install build-dep firefox
    apt-src install firefox

# 3 Building Firefox

TODO