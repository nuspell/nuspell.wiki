This page offers a way to quickly see which version of Nuspell is been ported to which operating systems and which version has been packaged. If you are missing certain information or thanks to package maintainers, please report that in an [issue](https://github.com/nuspell/nuspell/issues).


## 1 Platform-independent
### Vcpkg

Run the following command

    ./vcpkg install nuspell

Here you can find the Link to the [port-file](https://github.com/microsoft/vcpkg/tree/master/ports/nuspell).

### Conan.io

HELP WANTED

### Cget

HELP WANTED

### Hunter

HELP WANTED

### Software Network

https://software-network.org/org.sw.demo.nuspell thanks to [egorpugin](https://github.com/egorpugin)

### CPPAN

https://cppan.org/pvt.nuspell.org.nuspell thanks to [egorpugin](https://github.com/egorpugin)

Is this still relevant? CPPAN looks like it is unmaintained.

## 2 Linux
### Debian

Version upgrade requests should done via `reportbug` on a Debian system

[FRP](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=925921)

Search packages via https://packages.debian.org/search?keywords=nuspell

Building your own packages can be done with https://github.com/nuspell/misc-nuspell/tree/master/packaging


### Ubuntu

Version upgrades should come via Debian and upgrade requests should only be filed there

Search packages via https://launchpad.net/ubuntu/+source/nuspell and https://packages.ubuntu.com/search?keywords=nuspell

The latest stable release can be installed from our [PPA](https://launchpad.net/~nuspell/+archive/ubuntu/ppa)

    sudo add-apt-repository ppa:nuspell/ppa
    sudo apt-get update
    apt-cache search nuspell
    sudo apt-get install nuspell

Building your own packages can be done with https://github.com/nuspell/misc-nuspell/tree/master/packaging


### Fedora

RFP

Search packages via https://apps.fedoraproject.org/packages/s/nuspell

Building your own packages can be done with https://github.com/nuspell/misc-nuspell/tree/master/packaging


### Red Hat

SEE [FEDORA](#fedora)

Search packages via https://access.redhat.com/search/#/?q=nuspell

Building your own packages can be done with https://github.com/nuspell/misc-nuspell/tree/master/packaging


### Arch Linux

Search packages via https://aur.archlinux.org/packages/nuspell/ thanks to [ariasuni](https://github.com/ariasuni)

More information can be searched via https://archlinux.org/packages/?q=nuspell


### openSUSE

HELP WANTED

Search packages via https://software.opensuse.org/search?utf8=✓&q=nuspell


### Gentoo

Search packages via https://packages.gentoo.org/packages/app-text/nuspell thanks to [hartwork](https://github.com/hartwork)


### Void Linux

Void Linux source package is at https://github.com/void-linux/void-packages/tree/master/srcpkgs/nuspell thanks to [Johnnynator](https://github.com/Johnnynator)

Search packages via https://voidlinux.org/packages/


### OpenMandriva

OpenMandriva soure package is at https://github.com/OpenMandrivaAssociation/nuspell thanks to [tpgxyz](https://github.com/tpgxyz)


### NixOS

NixOS source package is at https://github.com/NixOS/nixpkgs/tree/master/pkgs/development/libraries/nuspell thanks to [fpletz](https://github.com/fpletz)

Search packages via https://nixos.org/nixos/packages.html?channel=nixos-19.09&query=nuspell and https://nixos.org/nixos/packages.html?channel=nixos-unstable&query=nuspell and https://nixos.org/nixos/packages.html?channel=nixpkgs-unstable&query=nuspell


### Linuxbrew

See Homebrew under macOS


## 3 BSD
### FreeBSD

FreeBSD package is found at https://www.freshports.org/textproc/nuspell thanks to [jbeich](https://github.com/jbeich)

Search packages via https://www.freebsd.org/cgi/ports.cgi?query=nuspell


### NetBSD

NetBSD package is found at https://pkgsrc.se/wip/nuspell thanks to [bsiegert](https://github.com/bsiegert)

Search packages via http://pkgsrc.se/search.php?so=nuspell


### OpenBSD

HELP WANTED

Search packages via http://openports.se/textproc/nuspell and http://ports.su/textproc/nuspell


## 4 Windows

See [Vcpkg](#vcpkg) under Platform-independent


### Cygwin

Search packages via https://cygwin.com/cgi-bin2/package-grep.cgi?grep=nuspell


### Msys2

HELP WANTED


### Chocolatey

HELP WANTED


## 5 MacOS


### Homebrew

[FRP](https://github.com/Homebrew/homebrew-core/pull/50685)

Building your own packages can be done with https://github.com/nuspell/misc-nuspell/tree/master/packaging

Search packages via https://formulae.brew.sh/formula/nuspell


### MacPorts

HELP WANTED

Search packages via https://www.macports.org/ports.php?by=name&substr=nuspell


### Fink

[HELP WANTED](https://sourceforge.net/p/fink/package-requests/)

Search packages via http://pdb.finkproject.org/pdb/browse.php?summary=nuspell


## 6 Haiku

Haiku port is at https://github.com/nuspell/nuspell/pull/44 thanks to [mmuman](https://github.com/mmuman)

More information can be searched via https://depot.haiku-os.org/#!/?srchexpr=nuspell