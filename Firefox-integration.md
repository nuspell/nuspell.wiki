This page documents development of Nuspell integration in Firefox on Ubuntu
20.04 LTS.

# 1 Prerequisites

Installed prerequisites as documented in the file README.md and
[[Enchant integration|Enchant-integration#1-build-and-install-nuspell]].

# 2 Downloading Firefox source files

Several methods exist, but here the source files from Github are used. Create a
fork of the repo on https://github.com/mozilla/gecko-dev and clone it with:

    git clone https://github.com/nuspell/gecko-dev.git

Subsequently, get upstream with:

    cd gecko-dev
    git remote add upstream https://github.com/mozilla/gecko-dev.git
    git fetch upstream

So that when needed, rebase with upstream is possible with:

    git rebase -i upstream/master
    git push -f origin

Best is to stick to a specific working upstream commit during development.

The branch in which the final integration is kept is called `nuspell`. The
legacy development branch is called `nuspell-old`. Th current development
branch is `nuspell-dev` and was created with:

    git checkout nuspell
    git checkout -b nuspell-dev nuspell
    git push --set-upstream origin nuspell-dev

# 3 Installing build tools

It is very **important** to (re)read the
[Mozilla Developers guide](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Simple_Firefox_build/Linux_and_MacOS_build_preparation)
as how to build Firefox as it can change.

Install clang:

    apt-get install clang

Note: building with clang version 9 can result in a segmentation fault on some
hardware and is best avoided. Version 10 is preferred, version 8 also works.

Add at the bottom of `~/.profile` the lines:

    export PATH="$HOME/.cargo/bin:$PATH"
    export PATH="$HOME/.mozbuild/git-cinnabar:$PATH"
    export PATH="$HOME/.local/bin:$PATH"

Then, run:

    . ~/.profile

and check if the path has been extended with:

    echo $PATH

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

and choose `2` for building Firefox without artifacts.

When prompted for your password to install packages, please do so. Also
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

and run the application with:

    ./mach run

# 4 Documentation

Documentation can be generated with:

    sudo apt-get install npm
    sudo npm install -g jsdoc@3.5.5
    ./mach doc

This will start a local web service on port 5500 and open a web browser to it.
Make sure to stop the web service with `Ctrl+C` when done using the
documentation. This documentation is not related to using the spelling checker.

See also online documentation:
* https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Guide/Internal_strings
* https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Glue_classes

Doxygen can also be used to generate API documentation of the source files, but
it is not supported in the repo.

# 5 Testing

See also
https://developer.mozilla.org/en-US/docs/Mozilla/QA/Running_automated_tests

## 5.1 Manual user tests

Manual user test can be run with mainly:

    ./mach run extensions/spellcheck/tests/mochitest/test_bug1170484.html

and additionally:

    ./mach run extensions/spellcheck/tests/mochitest/test_bug1272623.html

where the checking is initialed on a page load. When the text area to check is
clicked once, the check will be done again and if needed the red squiggly lines
will appear under the incorrectly spelled word. With right click on an
incorrectly spelled word, the suggestions can be viewed.

## 5.2 Manual Non-ASCII user tests

Dictionaries as add-ons for Firefox can be found at
https://addons.mozilla.org/en-US/firefox/language-tools/
Links below can be installed manually by clicking the `Add to Firefox` button.

For testing UTF-8 encoding with non-ASCII characters, install Belarusian
dictionary
https://addons.mozilla.org/en-US/firefox/addon/belarusian-spellcheck-webext/
and test `белаурская` which should be incorrect and suggest `беларуская`.

For testing ISO8859-1 encoding, install Aragonese dictionary
https://addons.mozilla.org/en-US/firefox/addon/corrector-ortografico-aragones/
and test `araognés` which should be incorrect and suggest `aragonés`.

For testing ISO8859-2 encoding, install Czech dictionary
https://addons.mozilla.org/en-US/firefox/addon/czech-spell-checking-dictionar/
and test `češitna` which should be incorrect and suggest `čeština`.

For testing ISO8859-15 encoding, install Italian dictionary
https://addons.mozilla.org/en-US/firefox/addon/dizionario-italiano/
and test `itailano` which should be incorrect and suggest `italiano`.

For testing KOI8-R encoding, install Russian dictionary from
Install manually Russian dictionary Firefox add-on for KOI8-R testing from
https://addons.mozilla.org/en-US/firefox/addon/russian-spellchecking-dic-3703/
and test `русксие` which should be incorrect and suggest `русские`.

## 5.3 Manual user test system dictionary

The following lines need to be in `~/.mozbuild/machrc` in order to enable
searching and loading for system dictionaries:

    [runprefs]
    spellchecker.dictionary_path=/usr/share/hunspell

For testing system dictionary with UTF-8 encoding, install Dutch dictionary:

    sudo apt-get install hunspell-nl

Test `Nedelrands` which should be incorrect and suggest `Nederlands`.

For testing system dictionary with ISO8859-7 encoding, install Greek dictionary:

    sudo apt-get install hunspell-el

Test `Εληλνικά` which should be incorrect and suggest `Ελληνικά`.

## 5.4 Unit tests

Unit tests can be run with:

    ./mach test extensions/spellcheck/nuspell/tests/unit/test_nuspell.js
    ./mach test extensions/spellcheck/nuspell/tests/unit/test_nuspell_unicode_paths.js

Here `test` can also be `xpcshell-test`. Note that these scripts for the
Hunspell implementation had a bug and did not read the last line of the good and
wrong files. This has been fixed here.

## 5.5 Integration tests

Integration tests can be run with:

    ./mach test extensions/spellcheck/tests/mochitest/test_bug1170484.html
    ./mach test extensions/spellcheck/tests/mochitest/test_bug1272623.html

use `Ctrl+Q` to quit a test. Here `test` can also be `mochitest`

## 5.6 Browser chrome tests

Browser chrome tests can be run with:

    ./mach test extensions/spellcheck/tests/chrome/test_add_remove_dictionaries.xhtml

Here `test` can also be `mochitest-browser` or `mochitest -f browser`.

All tests can be run with:

    ./mach test extensions/spellcheck/

# 6 Development

Refactor existing spellchecker to use Nuspell. Use build and run command from
above and and git to commit to the fork. Separate types of changes in commits,
such as code, tests, comments, etc.. Use a PR to submit the work for review at
Mozilla.

Include in the commit the fix for Pop OS! in
`python/mozboot/mozboot/bootstrap.py`. Skip in the commit these files (ask
Mozilla contact for adding it to `.gitignore`?):
* ipc/ipdl/ipdl/ipdl_lextab.py
* ipc/ipdl/ipdl/ipdl_yacctab.py

The files are located in `extensions/spellcheck/` and are divided over five
directories. The interface is defined in `idl/`, not that the implementing
methods' name all start with an uppercase character. The implementation is in
`src/'. In `locales/` are the default `en_US` dictionary. Top-level tests for
the extension are found in `tests/`.

Most relevant directory is `nuspell/` which contains unit tests in `tests/`. The
Nuspell code is found in `src/` and has an update script. with `update.sh`. Bulk
of the integration is done in the `glue/`: directory.

To enable debug messages to the command line, uncomment in
`src/mozInlineSpellChecker.cpp` the line:

    //#define DEBUG_INLINESPELL

and in `src/mozInlineSpellWordUtil.h` uncomment the line:

    //#define DEBUG_SPELLCHECK

but are not that relevant for the integration.

Temporary debug messages that have been added to source files and start with:

      printf("DEBUG

To update the Nuspell code, do:

    cd extensions/spellcheck/nuspell/
    ./update.sh 3.1.1 # or ./update.sh nothrows
    cd ../../..

Note that files in `config/external/lgpllibs/` has been changed to support
`nuspell/src` to be included into `lgplslibs` instead of `libxul` because of
license considerations.

# 6 IDE Qt Creator

See https://firefox-source-docs.mozilla.org/contributing/editor.html and
https://developer.mozilla.org/en-US/docs/Developer_Guide/Editor_Configuration .
Also activate the plugin called
`CompilationDatabaseProjectManager (experimental)`. Use the following
command (until configuration changes):

    ./mach build-backend -b CompileDB

This will generate `./obj-x86_64-pc-linux-gnu/compile_commands.json` which can


# 7 Amending ICU config

The following files influence the ICU config:
- `intl/update-icu.sh`
- `intl/icu_sources_data.py`
- `intl/icu/data_filter.json`
- `config/external/icu/defs.mozbuild`

Note that in the JSON file, an `exclude` cannot be changed into an `include` but
simply has to be removed. See also
https://github.com/unicode-org/icu/blob/master/docs/userguide/icu_data/buildtool.md
and https://searchfox.org/mozilla-central/source/intl/icu/README.md

A build with altered configuration is done with:

    cd intl/
    export PYTHONPATH="/home/USERNAME/WORKSPACE/gecko-dev/python/mozbuild/"
    ./update-icu.sh https://github.com/unicode-org/icu.git release-67-1
    cd ..
    ./mach build

Changes to ICU are:
- enabling break iterator to enable `toTitle()`
- enabling legacy conversion to support non-UTF character encoding

# 8 Moving to lgpllibs

Moving `nuspell/src` to lgpllibs is needed for licensing. This is out of scope
of the integration work. It needs: TODO

# 9 Clean up

    sudo npm uninstall -g jsdoc@3.5.5
    sudo dpkg -P npm
    sudo apt-get autoremove
