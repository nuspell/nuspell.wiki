<a href="https://repology.org/project/nuspell/versions">
    <img src="https://repology.org/badge/vertical-allrepos/nuspell.svg" alt="Packaging Status" align="right">
</a>

Nuspell can be installed easily from a software package. This page provides an overview of the packages for all the currently supported platforms.

## 1 Platform-independent

### Vcpkg

Install the [package](https://vcpkg.io/en/package/nuspell) with:

    ./vcpkg install nuspell

<!--
### Software Network (OUTDATED)

Install the [package](https://software-network.org/org.sw.demo.nuspell) with:

    ./sw install org.sw.demo.nuspell

Other package managers, maybe TODO: Conan.io, Cget, Hunter  -->

## 2 Linux

See also [package search](https://pkgs.org/search/?q=nuspell) for Linux and Unix.

### Ubuntu

Install the [package](https://packages.ubuntu.com/source/noble/nuspell) with:

     apt install nuspell libnuspell-dev

### Debian

Install the [package](https://packages.debian.org/source/bookworm/nuspell) with:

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

### Flatpak

Install the [package](https://flathub.org/apps/org.nuspell.Nuspell) with:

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

Install the [package](https://packages.msys2.org/base/mingw-w64-nuspell) with:

    pacman -S mingw-w64-x86_64-nuspell

<!-- Maybe todo: cygwin https://cygwin.com/packages.html, chocolatey, scoop  -->

## 5 MacOS

### Homebrew

Install the [formula](https://formulae.brew.sh/formula/nuspell) with:

    brew install nuspell

### MacPorts

Install the [package](https://www.macports.org/ports.php?by=name&substr=nuspell) with:

    port install nuspell

### Fink

Install the [package](http://pdb.finkproject.org/pdb/browse.php?summary=nuspell) with:

    fink install nuspell


## 6 Haiku

Install the [package](https://depot.haiku-os.org/#!/?srchexpr=nuspell) with:

    pkgman install nuspell
