<a href="https://repology.org/project/nuspell/versions">
    <img src="https://repology.org/badge/vertical-allrepos/nuspell.svg" alt="Packaging Status" align="right">
</a>

Nuspell can be installed easily from a software package. This page provides an overview of all the currently supported platforms for a wide range of popular but also less common operating systems. If you would like to help supporting more packaging systems, please create an [issue](https://github.com/nuspell/nuspell/issues) for it.

Ready to use descriptions of Nuspell can be found at on our [branding](https://github.com/nuspell/misc-nuspell/blob/master/packaging/Branding.md) page. Please, recheck the texts when updating packages for a major version upgrade.


## 1 Platform-independent

### Vcpkg

Install the [package](https://github.com/microsoft/vcpkg/tree/master/ports/nuspell) with:

    ./vcpkg install nuspell

<!--
### Software Network (OUTDATED)

Install the [package](https://software-network.org/org.sw.demo.nuspell) with:

    ./sw install org.sw.demo.nuspell

Other package managers, maybe TODO: Conan.io, Cget, Hunter  -->

## 2 Linux

See also [package search](https://pkgs.org/search/?q=nuspell) for Linux and Unix.

### Ubuntu

On Ubuntu 21.04+ install simply with:

     apt install nuspell libnuspell-dev

On older Ubuntu versions install via the
[PPA package](https://launchpad.net/~nuspell/+archive/ubuntu/ppa) with:

    add-apt-repository ppa:nuspell/ppa
    apt update
    apt install nuspell libnuspell-dev

This PPA won't be updated anymore. Use official Ubuntu repositories if possible or build from source.

### Debian

Install the [package](https://packages.debian.org/source/bullseye/nuspell) with:

    apt install nuspell libnuspell-dev

Version upgrade requests should be done via `reportbug` on a Debian system.

### Fedora

Install the [package](https://src.fedoraproject.org/rpms/nuspell) with:

    dnf install nuspell

### Arch Linux

Install the [package](https://www.archlinux.org/packages/extra/x86_64/nuspell/) with:

    pacman -S nuspell

### openSUSE

Install the [package](https://build.opensuse.org/package/show/openSUSE:Factory/nuspell) with:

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

### Manjaro

Install the [package](https://discover.manjaro.org/packages/nuspell) from the testing repo with:

    pacman -Si nuspell

### AppImage

<!--Update instructions and URL once available in AppImageHub.-->

Download the AppImage from our [release page](https://github.com/nuspell/nuspell/releases).

### Flatpak

<!--Once CLI is supported at https://flathub.org/apps/details/org.nuspell.Nuspell, use that URL below.-->

Install the [package](https://github.com/flathub/org.nuspell.Nuspell) with:

    flatpak install nuspell

### Snap

Install the [package](https://snapcraft.io/nuspell) with:

    snap install nuspell


## 3 BSD

### FreeBSD

Install the [package](https://www.freebsd.org/cgi/ports.cgi?query=nuspell)
([details](https://www.freshports.org/textproc/nuspell)) with:

    pkg install nuspell

### NetBSD

Install the [package](https://pkgsrc.se/wip/nuspell) with:

    pkg_add nuspell


## 4 Windows

Using [Vcpkg](#vcpkg) is the recommended way to use the library on Windows,
especially for MSVC.


### Msys2

Using MSYS2 is the recommended way to get the CLI tool. The package for Nuspell
in MSYS2 also provides the library ready to be used by the GCC in MSYS2.

Install the [package](https://github.com/msys2/MINGW-packages/blob/master/mingw-w64-nuspell/PKGBUILD) with:

    pacman -S mingw-w64-x86_64-nuspell

<!-- Maybe todo: cygwin https://cygwin.com/packages.html, chocolatey, scoop  -->

## 5 MacOS

### Homebrew

Install the formula from our [tap](https://github.com/nuspell/homebrew-nuspell) with:

    brew tap nuspell/nuspell
    brew update
    brew reinstall -v -s nuspell && brew test -v nuspell

<!-- See https://github.com/Homebrew/homebrew-core/pull/50685#issuecomment-591614333
about including into official Homebrew. -->

### MacPorts

Install the [package](https://www.macports.org/ports.php?by=name&substr=nuspell) with:

    port install nuspell

### Fink

Install the [package](http://pdb.finkproject.org/pdb/browse.php?summary=nuspell) with:

    fink install nuspell


## 6 Haiku

Install the [package](https://depot.haiku-os.org/#!/?srchexpr=nuspell) with:

    pkgman install nuspell
