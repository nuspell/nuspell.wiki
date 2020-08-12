<a href="https://repology.org/project/nuspell/versions">
    <img src="https://repology.org/badge/vertical-allrepos/nuspell.svg" alt="Packaging Status" align="right">
</a>

Nuspell can be installed easily from a software package. This page provides an overview of all the currently supported platforms for a wide range of popular but also less common operating systems. If you would like to help supporting more packaging systems, please create an [issue](https://github.com/nuspell/nuspell/issues) for it.

Ready to use descriptions of Nuspell can be found at on our [branding](https://github.com/nuspell/misc-nuspell/blob/master/packaging/Branding.md) page. Please, recheck the texts when updating packages for a major version upgrade.


## 1 Platform-independent

### Vcpkg

Install the [package](https://github.com/microsoft/vcpkg/tree/master/ports/nuspell) with:

    ./vcpkg install nuspell

### Conan.io

Contributions are welcome.

### Cget

Contributions are welcome.

### Hunter

Contributions are welcome.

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

<!-- Use https://apps.fedoraproject.org/packages/s/nuspell when it is online again.-->

Install the [package](https://rpmfind.net/linux/rpm2html/search.php?query=nuspell) from Rawhide with:

    dnf install nuspell

### Red Hat

See [Fedora](#fedora).

<!--Install the [package](https://access.redhat.com/search/#/?q=nuspell) with:

    yum install nuspell-->

### CentOS

See [Fedora](#fedora).

<!--Install the [package](https://access.redhat.com/search/#/?q=nuspell) with:

    yum install nuspell-->

### Arch Linux

Install the [package](https://archlinux.org/packages/?q=nuspell) with:

    pacman -Si nuspell

### openSUSE

Install the [package](https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=nuspell) with:

    zypper install Nuspell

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

Install the [package](https://abf.openmandriva.org/openmandriva/nuspell/build_lists) with:

    urpmi nuspell

### NixOS

Install the [package](https://nixos.org/nixos/packages.html?query=nuspell) with:

    nix-env -iA nixos.nuspell

### Linuxbrew

See [Homebrew](#homebrew) under macOS.

### Manjaro

Install the [package](https://discover.manjaro.org/packages/nuspell) from the testing repo with:

    pacman -Si nuspell

### SmartOS

Help the [package request](https://github.com/joyent/pkgsrc/issues/250).

<!--Install the [package](https://github.com/OpenMandrivaAssociation/nuspell) with:

    pkgin in nuspell-->

### AppImage

<!--Update instructions and URL once available in AppImageHub.-->

Download the AppImage from our [release page](https://github.com/nuspell/nuspell/releases/tag/v3.1.1) with:

    wget https://github.com/nuspell/nuspell/releases/download/v3.1.1/Nuspell-3.1.1-x86_64.AppImage

### Flatpak

<!--Once CLI is supported at https://flathub.org/apps/details/org.nuspell.Nuspell, use that URL below.-->

Install the [package](https://github.com/flathub/org.nuspell.Nuspell) with:

    flatpak install nuspell

### Snap

Install the [package](https://snapcraft.io/nuspell) with:

    snap install nuspell


## 3 BSD

### FreeBSD

Install the [package](https://www.freebsd.org/cgi/ports.cgi?query=nuspell) ([details](https://www.freshports.org/textproc/nuspell)) with:

    pkg install nuspell

### NetBSD

Install the [package](https://pkgsrc.se/wip/nuspell) with:

    pkg_add nuspell

### OpenBSD

Contributions are welcome.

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

Contributions are welcome.

### Chocolatey

Contributions are welcome.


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

Install the [package](https://www.macports.org/ports.php?by=name&substr=nuspell) with:

    port install nuspell

### Fink

Install the [package](http://pdb.finkproject.org/pdb/browse.php?summary=nuspell) with:

    fink install nuspell


## 6 Haiku

Help [packaging](https://github.com/haikuports/haikuports/issues/4718).

<!--Install the [package](https://depot.haiku-os.org/#!/?srchexpr=nuspell) with:

    pkgman install nuspell-->
