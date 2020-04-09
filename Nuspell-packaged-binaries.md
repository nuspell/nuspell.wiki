Nuspell can be installed easily from a software package. This page provides an overview of all the currently supported platforms for a wide range of popular but also less common operating systems. If you would like to help supporting more packaging systems, please create an [issue](https://github.com/nuspell/nuspell/issues) for it.


## 1 Platform-independent

### Vcpkg

Install the [package](https://github.com/microsoft/vcpkg/tree/master/ports/nuspell) with:

    ./vcpkg install nuspell

### Conan.io

Help wanted.

### Cget

Help wanted.

### Hunter

Help wanted.

### Software Network

Install the [package](https://software-network.org/org.sw.demo.nuspell) with:

    ./sw install org.sw.demo.nuspell

### CPPAN

Install the [package](https://cppan.org/pvt.nuspell.org.nuspell) by using `pvt.nuspell.org.nuspell` according to CPANN's documentation. CPPAN is still maintained but gradually being replaced by Software Network.


## 2 Linux

See also [package search](https://pkgs.org/search/?q=nuspell) for Linux and Unix.

### Debian

Help the [package request](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=925921) get promoted out of [new](https://ftp-master.debian.org/new.html).

<!--Install the [package](https://packages.debian.org/search?keywords=nuspell) with:

    apt-get install nuspell

Version upgrade requests should be done via `reportbug` on a Debian system.-->

Use Nuspell's [source package](https://github.com/nuspell/misc-nuspell/tree/master/packaging/deb) to build your own packges.

### Ubuntu

Install the [PPA package](https://launchpad.net/~nuspell/+archive/ubuntu/ppa) with :

    add-apt-repository ppa:nuspell/ppa
    apt-get update
    apt-get install nuspell

<!--Install the [package](https://packages.ubuntu.com/search?keywords=nuspell) with:

    apt-get install nuspell-->

Also see [Debian](#debian). Use Nuspell's [source package](https://github.com/nuspell/misc-nuspell/tree/master/packaging/deb) to build your own packges.

### Fedora

Help the [package request](https://bugzilla.redhat.com/show_bug.cgi?id=1820723).

Use Nuspell's [source package](https://github.com/nuspell/misc-nuspell/tree/master/packaging/rpm) to build your own packges.

<!--Install the [package](https://apps.fedoraproject.org/packages/s/nuspell) with:

    dnf install nuspell-->

### Red Hat

See [Fedora](#fedora).

<!--Install the [package](https://access.redhat.com/search/#/?q=nuspell) with:

    yum install nuspell-->

### CentOS

See [Fedora](#fedora).

<!--Install the [package](https://access.redhat.com/search/#/?q=nuspell) with:

    yum install nuspell-->

### Arch Linux

Install the AUR [package](https://aur.archlinux.org/packages/nuspell/) by adding to `/etc/pacman.conf` the following lines:

    [archlinuxorg]
    Server = http://repo.archlinux.org/$arch

and then continue with:

    pacman -Sy packer
    packer -S nuspell

<!--Install the [package](https://archlinux.org/packages/?q=nuspell) with:

    pacman -Si nuspell-->

### openSUSE

Help the [package request](https://forums.opensuse.org/showthread.php/539733-Request-for-package-Nuspell).

<!--Install the [package](https://software.opensuse.org/search?utf8=✓&q=nuspell) with:

    zypper install Nuspell-->

### Gentoo

Install the [package](https://packages.gentoo.org/packages/app-text/nuspell) with:

    emerge app-text/nuspell

### Void Linux

Install the [package](https://voidlinux.org/packages/) (search for `nuspell`) with:

    xbps-install -S nuspell

### Alpine Linux

Install the [package](https://pkgs.alpinelinux.org/packages?name=nuspell) with:

    apkg add nuspell

### OpenMandriva

Install the [package](https://github.com/OpenMandrivaAssociation/nuspell) with:

    urpmi nuspell

### NixOS

Install the [package](https://nixos.org/nixos/packages.html?query=nuspell) with:

    nix-env -iA nixos.nuspell

<!--https://github.com/NixOS/nixpkgs/tree/master/pkgs/development/libraries/nuspell-->

### Linuxbrew

See [Homebrew](#homebrew) under macOS.

### Manjaro

Help the [package request](https://forum.manjaro.org/t/package-request-nuspell/133619).

<!--Install the [package](https://gitlab.manjaro.org/packages?filter=nuspell) with:

    pacman -Si nuspell-->

### SmartOS

Help the [package request](https://github.com/joyent/pkgsrc/issues/250).

<!--Install the [package](https://github.com/OpenMandrivaAssociation/nuspell) with:

    pkgin in nuspell-->

<!--### AppImage

TODO: refactor to AppImageHub

Install the [package](https://github.com/nuspell/misc-nuspell/tree/master/packaging/appimage) with:

    wget TODO-->

<!--###Flatpak

TODO: refactor to Flathub

Install the [pacakge](https://github.com/nuspell/misc-nuspell/tree/master/packaging/flatpak) with:

    TODO flatpak-builder --force-clean --install build-dir org.nuspell.Nuspell.yaml-->


## 3 BSD

### FreeBSD

Install the [package](https://www.freebsd.org/cgi/ports.cgi?query=nuspell) ([details](https://www.freshports.org/textproc/nuspell)) with:

    pkg install nuspell

### NetBSD

Install the [package](https://pkgsrc.se/wip/nuspell) with:

    pkg_add nuspell

### OpenBSD

Help wanted.

<!-- Install the [open ports package](http://openports.se/textproc/nuspell) or the [ports package](http://ports.su/textproc/nuspell) with:

    pkg_add nuspell-->


## 4 Windows

See also [Vcpkg](#vcpkg) under Platform-independent.

### Cygwin

Help the [package request](https://cygwin.com/pipermail/cygwin/2020-April/244303.html).

<!--Install the [package](https://cygwin.com/cgi-bin2/package-grep.cgi?grep=nuspell) with:

    setup-x86_64.exe -q -P nuspell

or

    setup-x86.exe -q -P nuspell-->

### Msys2

Help wanted.

### Chocolatey

Help wanted.


## 5 MacOS

### Homebrew

Install the formula from our [tap](https://github.com/nuspell/homebrew-nuspell) with:

    brew tap nuspell/nuspell
    brew update
    brew reinstall -v -s nuspell && brew test -v nuspell

Also, help advance the [package request](https://github.com/Homebrew/homebrew-core/pull/50685#issuecomment-591614333).

<!--Install the [formula](https://formulae.brew.sh/formula/nuspell) with:

    brew install nuspell-->

### MacPorts

Help the [package request](https://trac.macports.org/ticket/60311).

<!--Install the [package](https://www.macports.org/ports.php?by=name&substr=nuspell) with:

    port install nuspell-->

### Fink

Install the [package](http://pdb.finkproject.org/pdb/browse.php?summary=nuspell) with:

    fink install nuspell


## 6 Haiku

Help [packaging](https://github.com/haikuports/haikuports/issues/4718).

<!--Install the [package](https://depot.haiku-os.org/#!/?srchexpr=nuspell) with:

    pkgman install nuspell-->
