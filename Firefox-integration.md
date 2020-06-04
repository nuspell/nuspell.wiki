This page documents development of Nuspell integration in Firefox on Ubuntu
20.04 LTS.

# 1 Installing Nuspell

See [[Enchant integration|Enchant-integration#1-build-and-install-nuspell]] to
install Nuspell for development purposes.

# 2 Downloading Firefox source files

## 2.a From GitHub (preferred)

Create a fork of the repo on https://github.com/mozilla/gecko-dev and clone it
with

    git clone https://github.com/nuspell/gecko-dev.git

Subsequently, get upstream with

    cd gecko-dev
    git remote add upstream https://github.com/mozilla/gecko-dev.git
    git fetch upstream

So that when needed, rebase with upstream is possible with

    git rebase -i upstream/master
    git push -f origin

## 2.b From Mercurial (unmaintained)

Follow this [manual](https://developer.mozilla.org/en-US/docs/Mozilla/Mercurial/Installing_Mercurial).

Which will instrcut to install Mercurial. Use:

    sudo apt-get install mercurial k3diff

or see [manual](https://mozilla-version-control-tools.readthedocs.io/en/latest/hgmozilla/installing.html).

Create the resource file `~/.hgrc` with this content:

    [ui]
    username = Your Name <name@domain.blah>
    merge = kdiff3
    
    [merge-tools]
    kdiff3.args=--auto -L1 base --L2 local --L3 other $base $local $other -o $output
    kdiff3.regkey=Software\KDiff3
    kdiff3.regappend=\kdiff3.exe
    kdiff3.fixeol=True
    kdiff3.gui=True
    
    [diff]
    git = 1
    showfunc = 1
    unified = 8
    
    [defaults]
    commit = -v

    [extensions]
    rebase=

Test your installation with:

    hg debuginstall

Then clone the repo with:

    hg clone https://hg.mozilla.org/mozilla-central/ firefox-source
    cd firefox-source
    hg status
    hg log
    hg diff

_This approach has been abandoned, but left here for documentation purposes._

## 2.c From tarbal (unmaintained)

Get the download URL from
https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Source_Code/Downloading_Source_Archives
and download e.g. with

    wget https://archive.mozilla.org/pub/firefox/releases/75.0/source/

Extract and copy with

    tar xf firefox-75.0.source.tar.xz
    cp -a firefox-75.0 firefox-75.0.orig

_This approach has been abandoned, but left here for documentation purposes._

## 2.d From source packages (unmaintained)

If `/etc/apt/sources.list` contains lines similar to

    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu focal main restricted universe multiverse
    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu focal-updates main restricted universe multiverse
    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu focal-backports main restricted universe multiverse
    deb [arch=amd64] http://nl.archive.ubuntu.com/ubuntu focal-security main restricted universe multiverse

then make sure also that the source versions are included, e.g.

    deb-src http://nl.archive.ubuntu.com/ubuntu focal main restricted universe multiverse
    deb-src http://nl.archive.ubuntu.com/ubuntu focal-updates main restricted universe multiverse
    deb-src http://nl.archive.ubuntu.com/ubuntu focal-backports main restricted universe multiverse
    deb-src http://nl.archive.ubuntu.com/ubuntu focal-security main restricted universe multiverse

(Make sure to have 30 GBs of free disk space before running the next commands. Aborting the last command or running out of disk space during that command can lock up dozens of GB on an EXT4 partition! Still have to find a remedy for this as the sum of disk free and disk used is less than total disk capacity according to `df`.)

Then run the commands

    apt-get update
    apt-get dist-upgrade
    apt-get install build-dep firefox
    apt-src install firefox

_This approach has been abandoned, but left here for documentation purposes._

# 3 Installing build tools

It is very **important** to (re)read the Mozilla Developers guide as how to
build Firefox changes regularly.

Install clang:

    apt-get install clang

Note: building with clang version 9 can result in a segmentation fault on some
hardware and is best avoided. Version 10 is preferred, version 8 also works.

Add at the bottom of (preferably) `~/.profile` or `~/.bash_aliases` the lines:

    export PATH="$HOME/.cargo/bin:$PATH"
    export PATH="$HOME/.mozbuild/git-cinnabar:$PATH"
    export PATH="$HOME/.local/bin:$PATH"

Then, run:

    . ~/.profile

or:

    . ~/.bash_aliases

and check if the path has been extended with:

    echop $PATH

Remove previously installed build tools:

    rm -rf ~/.cargo ~/.rustup ~/.mozbuild ~/.cache/pip

Support `pop` as a valid Debian distro by running:

    cd python/mozboot/mozboot/
    if [ $(grep -c "    'pop'," bootstrap.py) -eq 0 ]; then
        sed -i -e "s/    'neon',/    'neon',\n    'pop',/" bootstrap.py
    fi
    cd ../../..

Start the bootstrap process with:

    ./mach bootstrap

and choose `2` for building Firefox without artefacts.

When promted for your password to install packages, please do so. Also
respond to additional questions. Do not install build system telemetry
and do not install Mercurial (choose `3`) when you are working with Git.

It is possible that you have to rerun `./mach bootstrap`, do that as
many times as you need to and take note about instructions that are given.

Even if the path has been properly extended, open another shell or terminal
and run:

    ./mach install-moz-phab

Now you can run:

   ./mach configure

Then build with:

    ./mach build

See also https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Simple_Firefox_build/Linux_and_MacOS_build_preparation

<!--to document regarding .mozconfig-->
<!--ac_add_options - - disable-optimize-->
<!--ac_add_options - - enable-extensions=spellcheck-->
<!--ac_add_app_options browser - - enable-application=browser-->
<!--ac_add_options - - enable-application=browser-->
<!--ac_add_options - - disable-crypto-->
<!--mk_add_options MOZ_MAKE_FLAGS="-j4"-->

# 4 Documentation

Documentation can be generated with:

    sudo apt-get install npm
    sudo npm install -g jsdoc@3.5.5
    ./mach doc

This will start a local web service on port 5500 and open a web browser to it.
Make sure to stop the web service with `Ctrl+C` when done using the
documentation. This documentation is not related to using the spelling checker.

Run the application with:

    ./mach run

When a file called `Doxygen` is present, API documentation can be generated and
viewed with:

    sudo apt-get install doxygen
    doxygen
    firefox doxygen/html/index.html

See also:
* https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Guide/Internal_strings
* https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Glue_classes

# 5 Development

Use two clones, e.g.:
* `gecko-dev` where development for Nuspell takes place
* `gecko-dev-existing` where (debug/inspection) runs of the existing
implementation can be done, but no commits are made

Refactor existing spellchecker to use Nuspell. Use build and run command from
above and and git to commit to the fork. Separate types of changes in commits,
such as code, tests, comments, etc.. Use a PR to submit the work for review at
Mozilla.

Include in the commit the fix for Pop OS! in
`python/mozboot/mozboot/bootstrap.py`. Skip in the commit these files (ask
Mozilla contact for adding it to `.gitignore`?):
* ipc/ipdl/ipdl/ipdl_lextab.py
* ipc/ipdl/ipdl/ipdl_yacctab.py

The files are located in `extensions/spellcheck/` with:
* `nuspell/`: `tests/`, `glue/` and Nuspell `src/` with `update.sh`
* `src/`: top-level code of the extension
* `tests/`: top-level tests for the extension
* `locales/`: default `en_US` dictionary with `update.sh`
* `idl/`: interface definition of the extension

To enable debug messages to the command line, uncomment in
`src/mozInlineSpellChecker.cpp` the line:

    //#define DEBUG_INLINESPELL

and in `src/mozInlineSpellWordUtil.h` uncomment the line:

    //#define DEBUG_SPELLCHECK

Temporary debug messages have been added and start with:

      printf("DEBUG

To update the Nuspell code, do:

    cd extensions/spellcheck/nuspell/
    ./update.sh 3.1.1 # or ./update.sh nothrows
    cd ../../..

A test can be run with:

    ./mach run -n \
      extensions/spellcheck/tests/mochitest/test_bug1170484.html \
      extensions/spellcheck/tests/mochitest/test_bug1272623.html

where the checking is initialed on a page load. When the text area to check is
clicked once, the check will be done again and if needed the red squiggly lines
will appear under the incorrectly spelled word.

Note: the option `-n` prevents loading of a profile with potential user
dictionaries.

# 6 Clean up

    sudo npm uninstall -g jsdoc@3.5.5
    sudo dpkg -P npm
    sudo apt-get autoremove
